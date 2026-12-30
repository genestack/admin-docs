# Harmonise deployment

Harmonise lets users prepare the raw files of a study for ODM with the help of a large language model (LLM). Each Harmonise run is a Pod that the `applications` service starts through the Kubernetes API, in the release namespace, and steers by calling it over gRPC. The run Pod reads the study's files from S3 through ODM's storage service, keeps in ODM's internal storage a copy of them, the harmonised files and what the user reviews, imports the harmonised study through ODM's REST API with a token of the user who started it, and calls the LLM provider the user chose, with the user's own API key.

This page covers what a deployment needs for Harmonise: its settings in the Helm chart, the Kubernetes permissions, and the network access of the run Pods.

!!! note
    Harmonise is always on: there is no flag to enable it. Its settings have defaults, in the chart or in `applications` itself. Set the StorageClass of the runs' temporary directory where the cluster's default does not fit (see [Temporary directory](#temporary-directory)). Users name the bucket of each run, and the storage service needs a storage that covers it (see [Storage for run Pods](#storage-for-run-pods)).

## Components

| Component | Role |
| --- | --- |
| `applications` | Serves the Harmonise REST API at `/api/v1/harmonisation`, which the chart's Ingress routes to it with the rest of `/api`; starts and deletes the run Pods through the Kubernetes API; calls each run Pod over gRPC, on the Pod's port 9090, to start the run's steps and read what it reported. |
| Run Pods | One per run, named `harmonisation-run-<run id>` and labelled `genestack.com/kind: harmonisation-run`, in the release namespace beside processors-controller's jobs. Image `genestack/harmonisation`. They mount no ServiceAccount token and drop every Linux capability. Each mounts a volume of its own over `/tmp`, its temporary directory, created and deleted with the Pod, and serves gRPC on port 9090 to `applications`. |
| Storage service | Lists and reads the buckets the runs read, for the run Pods, which call its gRPC API on port 9090, and stores the files the runs keep in ODM's internal storage. |
| ClickHouse, database `harmonisation` | The history of every run, kept for good, with the ids of the files it stored. |
| MySQL, database `genestack_applications` | The LLM providers and their models; each user's LLM credentials; and the record of every API token of a run, never the token itself. |

The LLM providers and models users choose from are data in ODM, not chart values: users with the LLM Providers Administrator permission manage them in the ODM user interface. Every instance starts with one, OpenAI (`https://api.openai.com`).

## Settings: `frontend.harmonisation`

Harmonise is configured by `frontend.harmonisation` in `applications`' `application.yaml`, under `applications.files` in the chart's values:

```yaml
applications:
  files:
    "/var/lib/genestack/properties/application.yaml":
      frontend:
        harmonisation:
          pod:
            temporary-directory:
              storage-class: "<storage class>"
```

Helm merges these values with the chart's own, so set only the keys you change.

| Key | Default | Description |
| --- | --- | --- |
| `image.repository` | `<applications.image.registry, or global.imageRegistry>/genestack/harmonisation` | Registry and repository of the image run Pods start, without a tag. |
| `image.tag` | empty | The image's tag. Empty: the version of `applications` itself. |
| `kubernetes.namespace` | the release namespace | Namespace of the run Pods. The chart's Role and NetworkPolicies cover only the release namespace: if you change it, extend them to this one. |
| `clickhouse.url` | `jdbc:clickhouse://<ClickHouse hosts>:8123/harmonisation?createDatabaseIfNotExist=true&clickhouse.jdbc.v1=true` | The run history database. |
| `clickhouse.username` | `default` | The ClickHouse user `applications` connects to the run history database as. |
| `clickhouse.password` | `clickhouseDefaultPassword`, in `applications.secretFiles` | The password of ClickHouse's `default` user. See [ClickHouse database `harmonisation`](#clickhouse-database-harmonisation). |
| `pod.active-deadline-seconds` | `604800` (7 days) | How long a run Pod may run before Kubernetes stops it. |
| `pod.memory` | `4Gi` | Memory request and limit of the run container. |
| `pod.image-pull-policy` | `IfNotPresent` | Pull policy of the run container. |
| `pod.image-pull-secrets` | the chart's pull secrets, as every Pod of the chart gets | Pull secrets of the run Pods, comma-separated. |
| `pod.temporary-directory.size` | `10Gi` | Size of each run Pod's temporary directory. |
| `pod.temporary-directory.storage-class` | empty | StorageClass of the temporary directory. Empty: the cluster's default. |
| `pod.node-selector` | empty | Node labels a run Pod's node must have: the Pod's `nodeSelector`. Empty, as `pod.tolerations` and `pod.affinity`: any untainted node. See [Node placement](#node-placement). |
| `pod.tolerations` | empty | The run Pods' `tolerations`, for the taints of the nodes they may run on. |
| `pod.affinity` | empty | The run Pods' `affinity`, field names in camelCase as in a Pod's spec. |
| `pod.metadata.labels` | empty | Labels each run Pod and its temporary directory's claim get besides their own. |
| `pod.metadata.annotations` | empty | Annotations each run Pod gets besides its own. |
| `odm.url` | `http://<fullname>-applications:<applications.service.http.port>` | ODM's REST API, as run Pods call it: the `applications` Service itself, as an export also calls `/internal`, which the Ingress does not publish. |

`<fullname>` is the chart's full name: `fullnameOverride` if set, otherwise the release name if it contains `odm`, otherwise `<release>-odm`.

### Image

The run Pods start `genestack/harmonisation`, from the same registry as the other ODM images, with the chart's pull secrets. Leave `image.tag` empty: `applications` then starts the image of its own version, which every ODM release publishes. If you mirror ODM's images into your own registry, mirror this one too.

A run that cannot pull its image stays `PENDING`, and the user sees the reason, such as `ErrImagePull`.

### Run Pods' port 9090

Each run Pod serves gRPC on port 9090, its container port `run-control`. `applications` calls it there, at the Pod's own address, from any of its replicas: to start the run's steps, and to read what the run reported. A step that imports into ODM carries a token of the user who started the run, which acts in ODM as that user, and a step that calls the LLM carries the user's LLM key. The calls are neither authenticated nor encrypted.

With `networkPolicy.enabled: true`, `false` by default, the chart renders a NetworkPolicy, `<fullname>-harmonisation-runs`. It selects the run Pods by their label `genestack.com/kind: harmonisation-run`, and admits only the Pods of `applications`, on port 9090: a run Pod then takes no other connection.

- **If you use Harmonise, set `networkPolicy.enabled: true`, or add a NetworkPolicy of your own that does the same.** The cluster's network plugin must enforce NetworkPolicies. Otherwise, any Pod in the cluster can reach a run Pod's port, read what the run reported, and start its steps. It gets no token or key: those go only from `applications` to the run Pod.
- **Before you set it, check what else it limits**, as it turns on the chart's other NetworkPolicies too. The release's Pods, except those of `applications`, the storage service and processors-controller, then connect only to the release namespace, kube-dns and public IPv4 addresses: not to a database or mail server of yours at a private address elsewhere. All the release's Pods take connections only from the release namespace, `monitoring` and `clickhouse-operator`, besides those to the HTTP ports the Ingress routes to: the ClickHouse operator in `odm-ops`, where [How to deploy](../helm/how-to-deploy.md#deployment-process) installs it, needs a NetworkPolicy of your own that admits it.
- **Do not add the label `app.kubernetes.io/instance` to run Pods** with `pod.metadata.labels`. With `networkPolicy.enabled: true`, the chart's ingress policy, which selects Pods by that label, would then admit every Pod of the release namespace to them too.
- **Let `applications` reach the run Pods.** A NetworkPolicy or firewall of your own that restricts the egress of `applications` must allow port 9090 of the run Pods.

### Storage for run Pods

Runs read study files from S3, or from S3-compatible storage, through ODM's storage service. The user names the bucket and the folder when starting a run, and a later extraction can name another bucket. The chart sets no bucket for the runs. The run Pod lists the folder through the storage service, then has it register and read each file the run reads. Run Pods hold no storage credentials, and `applications` sends them none: the storage service reads every bucket with the credentials of its own storages, `genestack.storage.storages` in `storage.secretFiles`. Each run Pod gets the storage service's gRPC address in its `STORAGE_TARGET` environment variable: the address `applications` calls it on, `<fullname>-storage-headless:9090` with the chart's defaults.

A run reads a bucket only if a storage under `genestack.storage.storages.s3` covers it: one named after the bucket, or `"[*]"` for every bucket without its own (see [Problems with S3](../troubleshooting/aws-s3.md)). Allow that storage's credentials to list the bucket (`s3:ListBucket`) and read its files (`s3:GetObject`). On a bucket encrypted with SSE-KMS under a customer-managed KMS key, they also need `kms:Decrypt` on that KMS key (see [Cross-account S3 access](../clouds/aws.md#cross-account-s3-access)).

The storage service leaves the files of its internal location, `genestack.storage.internal.location`, out of every listing, and refuses to read a link inside it. So a run reads the internal location's bucket only outside the location's prefix, and nothing of a bucket that is the internal location as a whole, `s3://<bucket>`.

Runs write no file to the buckets they read. A run Pod writes files only into ODM's internal storage, `genestack.storage.internal.location`, through the storage service, so that the user can download them once the Pod is gone:

- **Input files.** Before an extraction reads a folder, the run Pod uploads every file of it. It does so once per run and folder: another extraction of the folder in the same run names the same files, and a new run stores them again.
- **Harmonised files.** Once a transformation has its result, with errors or not, the run Pod uploads every file of the package it wrote. Each transformation stores its own package. A transformation that fails before its result stores nothing; one that fails later lists the files it stored.
- **Review payloads.** Once an extraction or a transformation has its result, the run Pod uploads what the user reviews of it, a JSON file named `review.json`, of less than 16 MiB.

Each upload is a new file of the storage service, at `<file id>/<file name>` under the internal location. `applications` keeps the files' ids in the run's history in ClickHouse. The Harmonise REST API returns none of these ids: it numbers each run's files 1, 2, 3, …, and serves each file by its number. ODM never deletes these files, also once the run is over: the internal location grows with every run, by the size of each folder a run reads and of each package and review payload it writes. Give it room for them.

An export makes no second copy of the harmonised study's `study.tsv` and `samples.tsv`: ODM imports the transformation's stored copies, as the user who started the run. The study and its samples name them by file ids of their own, so deleting the study deletes only those ids, and the run's files stay.

See [Security notes](#security-notes) for which Pods can call the storage service.

### ClickHouse database `harmonisation`

`applications` keeps the history of every run in the ClickHouse database `harmonisation` (`clickhouse.url`): its start, with who started it and on which folder, everything the run Pod reported, each step it took included, and its end. While a run is open, `applications` reads its status and steps from the run Pod, and copies each report to the history as it comes; once the run is over, it reads them from the history. Runs are kept for good, with no TTL. `applications` creates the database on the cluster and migrates it at startup with its own changelog.

Include the database in your ClickHouse backups.

`applications` does not start without `clickhouse.url`, which the chart sets.

Every query of the database goes to the first live replica of its shard (`load_balancing=in_order`, `prefer_localhost_replica=0`), so that each replica of `applications` reads what another has just written. That replica takes all of Harmonise's queries.

Runs are numbered by ClickHouse's `generateSerialID`, whose counter lives in ClickHouse Keeper.

`applications` connects to the database as ClickHouse's `default` user (`clickhouse.username`), as its main ClickHouse connection does. The user's password is the chart's `clickhouseDefaultPassword`, empty by default. The chart passes it to `clickhouse.password` in `applications.secretFiles`, which it renders into the Secret `<fullname>-applications-secret-files`, mounted as `/var/lib/genestack/properties/secret.yaml`. `applications` reads `secret.yaml` after `application.yaml`, so the Secret's password replaces one set in `applications.files`: set `clickhouseDefaultPassword` instead.

The chart's own ClickHouse (`altinity.clickhouse.enabled`) gets the password's SHA-256 hash for its `default` user. An external ClickHouse needs the same password on its `default` user. With a wrong password, `applications` does not start.

### MySQL database `genestack_applications`

`applications` keeps Harmonise's other data in its own MySQL database, `genestack_applications`, and creates the tables at startup with the rest of its schema:

- the LLM providers and their models, in `LlmProvider` and `LlmModel`.
- each user's LLM credentials, in `UserLlmCredentials`, with the API key in plaintext (see [Security notes](#security-notes)).
- the record of every API token of a run, never the token itself, in `HarmonisationRunToken`.

A change to a provider updates its row. Providers are disabled, never deleted. When `applications` deletes a run's API tokens (see [Cleanup](#cleanup)), it deletes their records with them.

Your MySQL backups hold every user's LLM key.

### Active deadline

A run stays open until its user finishes it or its import succeeds. `pod.active-deadline-seconds` (7 days by default, waiting time included) bounds it: Kubernetes stops a run Pod still running after that long, and the run is `FAILED`. It also ends a step that never does. Raise it if your users' runs need longer.

### Temporary directory

Each run Pod gets a temporary directory for its intermediate results: a volume of its own, mounted over `/tmp`, which the pipeline finds in its `TEMPORARY_DIRECTORY` environment variable. It is a [generic ephemeral volume](https://kubernetes.io/docs/concepts/storage/ephemeral-volumes/#generic-ephemeral-volumes): Kubernetes creates its PersistentVolumeClaim, `harmonisation-run-<run id>-tmp`, with the run Pod's labels, those of `pod.metadata.labels` included, when the Pod is created, and deletes it with the Pod. So the files in it go with the Pod, and the claim needs no permission beyond the shared Role: Kubernetes creates it, not `applications`. The copies a run keeps in ODM's internal storage stay (see [Storage for run Pods](#storage-for-run-pods)).

The volume holds `pod.temporary-directory.size`, 10Gi by default. A step that fills it fails, with an error that starts `No space left` and says how much the directory holds, and the run stays open for the user's next step. Raise the size if your users' runs need more.

Set `pod.temporary-directory.storage-class` to a StorageClass, or check that the cluster's default one:

- **provisions volumes dynamically.** Otherwise the claim is never bound, and the run stays `PENDING` with `Unschedulable`. Prefer `volumeBindingMode: WaitForFirstConsumer`: with `Immediate`, on a cluster across zones, a volume can be created in a zone where the Pod cannot run.
- **deletes a volume with its claim**, with `reclaimPolicy: Delete`. With `Retain`, every run leaves a volume behind. On Amazon EKS, a gp3 class with `reclaimPolicy: Delete` fits.
- **enforces the size**, as block storage such as Amazon EBS does. With a provisioner that does not, such as a local-path or hostPath one, a run fills the node's disk instead of failing its step.
- **lets the Pod write to the new volume.** Run Pods run as user and group 999, with `fsGroup: 999`, and the volume must give that group write access, as Amazon EBS does. With a class that leaves the volume owned by root, such as one whose CSI driver ignores `fsGroup`, runs still start, but a write to `/tmp` fails with `Permission denied`, and the step fails with it, while the run stays open. Files that libraries create through Python's `tempfile` go to the container's own filesystem instead, outside the size.

Each run Pod holds one volume, which counts towards the node's limit of attached volumes and any storage quota of the namespace; a failed run's claim stays, and counts towards the quota, until the next cleanup.

### Node placement

Kubernetes places run Pods on any untainted node by default. `pod.node-selector`, `pod.tolerations` and `pod.affinity` set where, as processors-controller's `transformations.pod` does for transformation jobs. `applications` copies them into every run Pod's spec, as its `nodeSelector`, `tolerations` and `affinity`. `pod.metadata.labels` and `pod.metadata.annotations` add labels and annotations to every run Pod, and the labels to its temporary directory's claim too.

To run them on a node group of their own, labelled `harmonisation.node: "true"` and tainted `harmonisation.node=true:NoSchedule`, and to leave them out of Velero's backups:

```yaml
applications:
  files:
    "/var/lib/genestack/properties/application.yaml":
      frontend:
        harmonisation:
          pod:
            node-selector:
              harmonisation.node: "true"
            tolerations:
              - key: harmonisation.node
                operator: Equal
                value: "true"
                effect: NoSchedule
            metadata:
              labels:
                "[velero.io/exclude-from-backup]": "true"
```

To share the transformation jobs' nodes instead, set `pod.node-selector` to their `transformations.pod.node_selector`, such as `worker.node: "true"`.

The values are Kubernetes' own YAML, with one exception for map keys. A key holding a character other than a letter, a digit, `-` or `.` goes in brackets, quoted: `"[karpenter.sh/nodepool]": "harmonisation"`. Spring, which reads `application.yaml`, drops such characters from a bare key, with no error. So `karpenter.sh/nodepool` becomes `karpenter.shnodepool`, which no node has. Keys with dots only, such as `worker.node`, need no brackets. The rule covers map keys only: the `key` of a toleration or of a `matchExpressions` entry is a value, written as is.

The run's own labels, `genestack.com/kind`, `genestack.com/harmonisation-run-id` and `app.kubernetes.io/managed-by`, and its annotation `genestack.com/harmonisation-started-by` take precedence over configured ones of the same name. `applications` finds its run Pods by the labels, and the annotation tells whoever reads a Pod who started its run.

A node group in fewer zones than the cluster needs a temporary directory StorageClass with `volumeBindingMode: WaitForFirstConsumer` (see [Temporary directory](#temporary-directory)). With `Immediate`, the volume can be created in a zone with no node of the group, and the run stays `PENDING`.

### Cleanup

`applications` deletes a run's Pod once the run has shut down, and deletes the run's API tokens. Every 15 minutes, it also deletes the Pods and tokens of runs that are over, such as failed ones.

### Restarts and replicas of `applications`

`applications` keeps no run in memory: the state of an open run is in its run Pod, which keeps everything it reported until the Pod is deleted, and the state of a run that is over is its history in ClickHouse. So a restart of `applications`, such as a Helm upgrade, fails no run. A step in progress runs on meanwhile, and what the run reported reaches ODM once `applications` is back. A step that a user asks for just as the replica serving their request stops is in the run only if the run Pod took it: if the run does not list it, the user asks for it again.

For the same reason, Harmonise does not hold `applications` to one replica. Every replica checks the open runs every 2 seconds, and any replica serves any request about a run. A run Pod takes an extraction, a transformation or an export only if it follows the last step the Pod took, and none while it runs a step, so two replicas cannot both start one of the same run.

## Kubernetes permissions: the shared Role

`applications` and processors-controller run on the release's shared ServiceAccount, and manage their Pods with one Role, `<fullname>-processors-controller`, and its RoleBinding:

```yaml
rules:
  - apiGroups: [""]
    resources: ["pods", "pods/log", "pods/exec", "configmaps", "persistentvolumeclaims"]
    verbs: ["*"]
```

The chart renders them whenever `processorsController.rbac.enabled` is `true`, the default, even with processors-controller itself off (`processorsController.enabled: false`). The Role covers every Pod in the release namespace; `applications` touches only the Pods labelled as runs.

If you create RBAC yourself (`processorsController.rbac.enabled: false`), grant the release's ServiceAccount the same rules in the run Pods' namespace, or `applications` cannot start runs. Harmonise needs no permissions beyond those processors-controller already has.

`applications` uses its in-cluster ServiceAccount for the Kubernetes API, so it needs egress to the API server; the chart's egress NetworkPolicy leaves `applications` out for that reason.

## Network access of run Pods

Run Pods connect to:

| Destination | Why |
| --- | --- |
| kube-dns, in `kube-system`, port 53 (UDP and TCP) | Name resolution for every destination below. |
| `applications`, port 8080 (`odm.url`) | ODM's REST API, and the endpoints under `/internal` that import files from ODM's internal storage, with the user's token. |
| The storage service, `<fullname>-storage-headless`, port 9090 | The study files, and the files the run keeps in ODM's internal storage. The Service is headless: its name resolves to the storage service's Pods, which run Pods connect to directly. |
| Each LLM provider's base URL, over HTTPS | The LLM calls, with the user's API key. |

With `networkPolicy.enabled: true`, run Pods take connections only from `applications`, on port 9090 (see [Run Pods' port 9090](#run-pods-port-9090)). The chart's other NetworkPolicies select Pods by `app.kubernetes.io/instance`, which run Pods do not carry, so the chart does not restrict their egress. If your cluster does (a default-deny NetworkPolicy, an egress firewall), allow traffic from Pods labelled `genestack.com/kind: harmonisation-run` to these destinations, and from `applications` to the LLM providers.

### Egress to the LLM providers

Run Pods call the LLM provider of the run's user directly, from inside the cluster, and `applications` calls it to check a user's key when they save it and when they start a run, and to look a provider's models up when an LLM Providers Administrator adds it, gives it a new model or changes its API. By default that is `api.openai.com`, on port 443. A provider an LLM Providers Administrator adds in ODM needs the same egress to its base URL: agree with them which providers to offer. Where `applications` cannot reach a provider, nobody can add it, save a key for it or start a run with it.

These requests leave your network. Offer only providers your organisation accepts for the data your users work with.

## Security notes

- **LLM keys are stored in plaintext** in MySQL, in `genestack_applications.UserLlmCredentials`. Anyone who can read the database or its backups can read every user's key. Deleting or replacing credentials removes the old key from the table at once, but MySQL's binary logs keep every key saved until they are purged, 14 days or more later with the chart's MySQL (`binlog_expire_logs_seconds`). ODM never returns a key through its API or user interface. The key an LLM Providers Administrator enters to add or change a provider is not stored.
- **Calls to run Pods are not authenticated or encrypted.** `applications` sends a run's token, which acts as its user in ODM, and the user's LLM key to the run Pod in plaintext, and the run Pod answers whatever reaches its port 9090. Only a NetworkPolicy keeps other Pods out, where the cluster's network plugin enforces it, and the chart's is off by default. See [Run Pods' port 9090](#run-pods-port-9090).
- **The storage service authenticates no caller.** A run Pod can list and read every bucket the storage service's storages cover, read or delete ODM's own files by their ids, and upload new ones into the internal location, as any Pod that reaches the storage service's port 9090 can. With `networkPolicy.enabled: true`, the chart's ingress policy admits the Pods of the release namespace, run Pods included, and those of the `monitoring` and `clickhouse-operator` namespaces. With it `false`, the default, any Pod in the cluster can reach the port. Limit each storage's credentials to the buckets ODM needs (see [Storage for run Pods](#storage-for-run-pods)).

## Troubleshooting

List the run Pods, and read a run's log, which the Pod writes to its standard error only:

```shell
kubectl -n <namespace> get pods -l genestack.com/kind=harmonisation-run
kubectl -n <namespace> logs harmonisation-run-<run id>
```

`kubectl logs` works only while the Pod exists: a finished run's Pod is deleted once it has shut down, and a failed run's at the next cleanup, within 15 minutes. After that, the log is only in your cluster's log collection, if it has one.

- **A run stays `PENDING` with `ErrImagePull`:** the image, its tag or the pull secrets (see [Image](#image)).
- **A run stays `PENDING` with `Unschedulable`, or `SchedulerError`:** Kubernetes cannot schedule its Pod. Most often, its temporary directory's claim cannot be bound: no default StorageClass and no `pod.temporary-directory.storage-class`, a class that cannot provision, or the namespace's storage quota (see [Temporary directory](#temporary-directory)). Otherwise, no node matches `pod.node-selector`, `pod.tolerations` and `pod.affinity`, or a node group that scales from zero is still starting one (see [Node placement](#node-placement)). `kubectl -n <namespace> describe pvc harmonisation-run-<run id>-tmp` and `kubectl -n <namespace> describe pod harmonisation-run-<run id>` say why. Every run is `Unschedulable` for a moment as it starts, while Kubernetes creates the claim.
- **A step fails with `Permission denied` on `/tmp` in the run Pod's log:** check that the temporary directory's StorageClass gives the Pod's group write access to a new volume (see [Temporary directory](#temporary-directory)).
- **A run stays `PENDING` with no reason while its Pod is `Running`, or refuses its steps with 503:** `applications` cannot reach the run Pod's port 9090. Check that `applications` can reach the run Pods' addresses, and that any NetworkPolicy or firewall of yours admits, on port 9090, the Pods labelled `app.kubernetes.io/component: applications`, with the release's `app.kubernetes.io/name` and `app.kubernetes.io/instance`, to the Pods labelled `genestack.com/kind: harmonisation-run` (see [Run Pods' port 9090](#run-pods-port-9090)). Until `applications` can reach the Pod:
    - A run that is not ready yet stays `PENDING` until its Pod's deadline ends it, and is then `FAILED` (see [Active deadline](#active-deadline)). Finishing it before then ends it at once, `FINISHED` with `Finished before its Pod was ready`.
    - A run that has started its first step shows its steps as ODM last stored them, and the Harmonise API returns it with `connected` `false`. A step, or finishing the run, is refused with 503, and can be asked for again once the Pod answers. If the Pod ends first, the run is `FAILED`.
- **A run is `FAILED` with `The run's Pod is gone`:** its Pod was deleted, or Kubernetes had not created it a minute after the run started.
- **A run is `FAILED` with `Its Pod reported what run_control.proto does not allow: …`:** the run Pod broke the contract between the pipeline and `applications`. Check that `image.tag` is empty, or names the version of `applications` (see [Image](#image)).
- **The Harmonise API answers 503:** `applications` cannot reach the Kubernetes API or ClickHouse, or, for a review or a file download, the storage service, or, for a step or a finish, the run's Pod; check its log.
- **A transformation fails with `LLM_UNREACHABLE`, or starting a run, saving LLM credentials, or adding or changing an LLM provider with `No answer from …`:** the run Pod for a transformation, or `applications` for the others, cannot reach the provider's base URL (see [Egress to the LLM providers](#egress-to-the-llm-providers)).
- **An extraction cannot read its folder:** no storage of the storage service covers the bucket, its credentials lack `s3:ListBucket` or `s3:GetObject` on it, the folder is inside the storage service's internal location, or the run Pod cannot reach the storage service on port 9090 (see [Storage for run Pods](#storage-for-run-pods)).
- **An extraction or a transformation fails with `Failed to store … in ODM's storage: …`:** the run Pod could not upload the file the message names, an input file, a file of the package or the review payload (`review.json`), into the internal location. The message ends with the storage service's status. The run's log says why, in a line `Upload of <name> failed: the storage service answered <status>: <details>`, and so does the storage service's log. Check that the run Pod reaches the storage service on port 9090, and that the credentials of the storage that covers the internal location's bucket allow `s3:PutObject` there: a refusal is `INTERNAL`, with `StatusCode: 403` in the log line (see [Storage for run Pods](#storage-for-run-pods) and [Problems with S3](../troubleshooting/aws-s3.md)).
- **A step fails with `No space left`:** the run's temporary directory is full. Raise `pod.temporary-directory.size` (see [Temporary directory](#temporary-directory)).
