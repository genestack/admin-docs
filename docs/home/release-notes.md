# Release notes

## Version 1.66

!!! tip ""
    Helm chart version 1.66.0

### nginx removed from the Helm chart

The Helm chart no longer deploys nginx in front of ODM. Its Ingress, named after the release, routes each path
straight to the Service that serves it: `/ui`, `/swagger`, `/user-docs`, `/mail` and `/mcp` to their Services, and
`/`, `/frontend` and `/api` to `applications`. The upgrade replaces the Ingress `<release>-nginx` with it.

`/frontend` holds the REST API of the UI and the pages of the UI before `/ui`. `/api` holds the public API, SCIM at
`/api/v1/scim` among it. nginx sent every path it did not route elsewhere to `applications`. The Ingress routes no
other path: the Ingress controller answers `404` to it.

Move your `nginx.ingress` values to `ingress`. Its `hosts` is a list of host names, without paths:

```yaml
ingress:
  className: alb
  annotations: {}
  hosts:
    - "{{ .Values.global.hostname }}"
```

The security headers, which nginx added, are now the Ingress controller's to do, see
[Kubernetes requirements](requirements/kubernetes.md). The chart's default `ingress.annotations` set them up for the AWS
Load Balancer Controller and for F5's NGINX Ingress Controller 5.5 or later. Each controller ignores the other's
annotation. Another controller needs annotations of its own. Your values merge into the defaults: set one to `null` to
drop it. On an ALB the headers are attributes of the HTTPS 443 listener only. Every Ingress with the same
`alb.ingress.kubernetes.io/group.name` shares that listener, so the headers apply to the group's other Ingresses too.
An Ingress in the group that sets another value for one of these attributes makes the AWS Load Balancer Controller
fail the whole group. To drop the ALB's default, set `alb.ingress.kubernetes.io/listener-attributes.HTTPS-443: null`
in `ingress.annotations`.

In 1.65 the chart's nginx set `Strict-Transport-Security: max-age=31536000` on every response, and
`X-Content-Type-Options: nosniff`, `X-Frame-Options: SAMEORIGIN` and `X-XSS-Protection: 1; mode=block` on `2xx` and
`3xx` responses. nginx drops the server's headers in a location with an `add_header` of its own, such as
`Cache-Control`. So they reached only `ui`, the redirects to `/ui`, the SCIM path
`/frontend/rs/genestack/scim-integration/default-released/scim`, `mailpit`, the helper page of `swagger` at `/swagger`
and `/swagger/helper`, and the `/user-docs` redirect. They did not reach the rest of `applications`, `mcp`, the other
pages of `swagger` or the pages of `user-docs`.

With the chart's defaults, the Ingress controller sets `Strict-Transport-Security`, `X-Content-Type-Options` and
`X-Frame-Options`, with the same values, on every response. A page of `applications`, `user-docs` or `mcp` in a frame
of another origin no longer loads. No one sends `X-XSS-Protection` any more.

With the chart's defaults, the ALB replaces a header the service sends itself with its configured value. So
`X-Frame-Options: DENY` from `swagger` and from `/consent`, the OAuth consent page of `mcp`, becomes `SAMEORIGIN`.
`swagger` also sends `Content-Security-Policy: frame-ancestors 'none'`, so no page frames `swagger`. F5's NGINX
Ingress Controller adds its `X-Frame-Options` beside the service's, and a browser refuses to frame a page with two
values.

The nginx example streams uploads with the snippet `nginx.org/location-snippets`. So the controller must run with
`-enable-snippets`. That flag lets any Ingress on the controller, from any namespace, add raw nginx configuration.
Without it, remove the snippet from the example. To stream uploads then, set
`location-snippets: proxy_request_buffering off;` in the controller's ConfigMap: the controller then streams uploads
for every Ingress it serves. The
example does not support the community ingress-nginx controller, which reached its end of life in March 2026. If your
controller in front of 1.65 was ingress-nginx, it ignores the example's `nginx.org/*` annotations and the chart's
default `nginx.org/add-header`. It gives ODM its defaults, a 1 MB limit on request bodies, 60 s timeouts and no security
headers: set their equivalents on that controller, or move to F5's NGINX Ingress Controller.

nginx answered `/` and the pages of the UI before `/ui` with a `301` redirect to their `/ui` pages, with the query
string kept. `applications` now answers them with the same redirect.

| Path | nginx redirected to |
| --- | --- |
| `/` | `/ui` |
| `/frontend/endpoint/application/run/genestack/web` and `.../web/<page>` | `/ui` and `/ui/<page>` |
| `/frontend/endpoint/application/run/genestack/signin` and `.../signin/<page>` | `/ui/signin` and `/ui/signin/<page>` |
| `/frontend/endpoint/application/run/genestack/staticpages/privacy-notice.html` | `/ui/privacy-notice` |

The emails ODM sends for password recovery, email confirmation and API tokens link to these pages, such as
`.../genestack/signin/reset-password?token=...`. Their links keep working, in emails sent before the upgrade too.

nginx compressed its responses with gzip. `ui` and `user-docs` now compress their own. Nothing compresses the
responses of `applications`, the REST API among them, until ODM-13998 (actuator paths and compression in
`applications`).

`nginx.ingressScim` is gone: a separate host for SCIM is now an Ingress in `extraObjects`, see
[SCIM with Azure AD](single-sign-on/scim/azure.md). `nginx.developmentSettings` is gone. The Ingress routes the
metrics it let through, see [Health and metrics](#health-and-metrics).
The `Access-Control-Allow-Origin: *` header that `nginx.developmentSettings` also added is not needed: `applications`
answers CORS itself. It returns each `Origin` that matches `genestack.connections.cORSPatterns`, which is `".*"`, every
origin, by default.

The chart does not render values that still contain an `nginx` section, and its error message points to `ingress`.
Values of your own that call `<release>-nginx:8080`, in `envVars` for example, must call
`<release>-applications:8080` instead.

On AWS:

- With an ALB the AWS Load Balancer Controller creates, each Service becomes a target group of its own. The chart's
  default `<component>.service.annotations` set `alb.ingress.kubernetes.io/healthcheck-path` of `applications`,
  `ui`, `swagger`, `userDocs`, `mailpit` and `mcp` to `/frontend/endpoint/isAlive`, `/ui/`, `/swagger/helper/`,
  `/user-docs/`, `/mail/readyz` and `/health`, on the traffic port. Other controllers ignore them. Your values merge
  into the defaults: set one to `null` to drop it, and its target group checks `/`. The old example set the
  path in `nginx.ingress.annotations`: leave it out of `ingress.annotations`, where it applies to every Service that
  sets none. An Ingress without `alb.ingress.kubernetes.io/group.name` has an ALB of its own, so the controller
  replaces the ALB of `<release>-nginx` with a new one, under a new DNS name: update the DNS record, unless External
  DNS does it.
- With an ALB you created yourself, replace the target group and the TargetGroupBinding of `<release>-nginx` with
  one per Service, and add the listener rules and attributes, see [AWS](clouds/aws.md#recommended-steps-for-eks-configuration).
  The target group of `applications` checks `/frontend/endpoint/isAlive` on its traffic port.

### Health and metrics

The actuators of `applications` and `core`, their health checks and Prometheus metrics, keep their paths on port 8080:
`/frontend/endpoint/actuator` and `/backend/endpoint/actuator`. The chart's probes, ServiceMonitors and fluent-bit
inputs call them as before.

The Ingress routes the actuator of `applications` through `/frontend`, its health included, as nginx did. It does not
route `core`. It also routes two paths nginx answered with `404`: the metrics of `applications`,
`/frontend/endpoint/actuator/prometheus`, and those of `core` through `applications`, `/frontend/endpoint/proxy`.
Anyone who reaches the Ingress reads them. ODM-13998, which lands first, moves the actuator off `/frontend` and
removes the proxy.

With `networkPolicy.enabled`, the NetworkPolicy `<release>-ingress-routes` opens port 8080 of `applications`, its
actuator included, to any address: it has no `from`. With an ALB of target type `ip`, any host in the VPC that reaches
the pod's IP address reaches the actuator, its metrics among it. Port 8080 of `core` stays closed to the Ingress
controller, so an Ingress of your own to `core` needs a NetworkPolicy of your own too.

### odm-sdk

odm-sdk 1.66 finds the server with `/frontend/endpoint/isAlive`, in place of `/frontend/endpoint/actuator/health`.
`/frontend/endpoint/isAlive` answers `200` with the body `true`, to any method, without sign-in. `applications` still
serves `/frontend/endpoint/actuator/health` through the Ingress, so an older odm-sdk keeps working.

### The storage service replaces the rclone Deployment

!!! danger

    ODM 1.66 refers to files by the storage service's ids, where earlier versions stored links. After the upgrade,
    core moves the links of earlier versions to the storage service in the background, which may take hours on a
    large instance. Core reports ready at once. Until it has tried each link, core starts no task and skips its
    garbage collection. Meanwhile, a file whose link has not moved yet may fail to read. Before you upgrade, make
    the storage service's storages cover every bucket the old links name. A file whose link fails to move stays
    unreadable until a later start of core moves it. The upgrade copies to `<file id>/<file name>` in
    `genestack.storage.internal.location` every `s3://` link inside the location. It also copies every `s3://` link
    that an object marked `File copy stored` or `genestack.managed:data` holds in its data URL or metadata Source, in
    every value that holds the link. 1.62 to 1.65 marked their uploads `File copy stored`, and 1.62 marked every
    attached file, the uploads of 1.54 to 1.61 included, `genestack.managed:data`. The upgrade keeps the originals.
    So the location needs room for a second copy of those files, and the copies add their time to the migration.
    Every other link outside the location stays an external file, read through the storage that covers its bucket:
    keep its credentials after the upgrade.
    See [The upgrade moves file links to the storage service](#the-upgrade-moves-file-links-to-the-storage-service).

This release adds the storage service, the only ODM component that calls rclone. Core, applications and func-job read,
write and copy files through it. It runs two containers in one Pod, `storage` and `rclone`, under the `storage` key of
the Helm chart. The standalone `rclone` Deployment and Service, and the `rclone` key, are removed.

The storage settings move to the `storage` key:

| Before 1.66 | From 1.66 |
| --- | --- |
| `genestack.rclone` in the `core`, `applications` and `funcJob` files | `genestack.storage.storages` in `storage.secretFiles` |
| `frontend.aws.bucket` and `frontend.aws.pathInBucket` in the `applications` files | `genestack.storage.internal.location` in `storage.files`, a URL: `s3://<bucket>` or `s3://<bucket>/<pathInBucket>` |

Remove every `genestack.rclone` block and both `frontend.aws` settings from your values. `storage.secretFiles`
is stored in a Kubernetes Secret, so the storages' credentials stay out of ConfigMaps. The `s3-bucket-*.yaml` files
in the chart's `examples` directory show the new shape. For example:

```yaml
storage:
  files:
    "/app/config/application.yaml":
      genestack:
        storage:
          internal:
            location: "s3://<AWS_S3_BUCKET_NAME>"
  secretFiles:
    "/app/config/storages/application.yaml":
      genestack:
        storage:
          storages:
            s3:
              "[*]":
                provider: "AWS"
                envAuth: true
                region: "<AWS_REGION>"
            http:
              noEscape: true
            local: {}
```

`genestack.storage.internal.location` is required. Build it from your old values: `s3://`, the bucket that
`frontend.aws.bucket` named, then `/` and `frontend.aws.pathInBucket` if you set one. For example,
`s3://<AWS_S3_BUCKET_NAME>` for a whole AWS bucket, or `s3://main` for a MinIO bucket named `main`. `s3://` is the
only scheme the storage service accepts. It does not start when the location is missing, malformed or of another
scheme, or when `genestack.storage.storages.s3` has neither an entry named after its bucket nor `"[*]"`.

Each call of the storage service's health or readiness check reads the object `.health/storage-service` under the
location, such as `s3://main/storage/.health/storage-service` for the location `s3://main/storage`. The chart's
readiness probe calls it every 5 s, and the storage service's gRPC health service calls it every 5 s too. When the
object is missing, the check lists `.health` and writes the object, one line of text. So the credentials of the storage
that covers the location's bucket need `s3:GetObject` and `s3:PutObject` on that object, and `s3:ListBucket` on the
bucket. The check fails when the store does not answer within 2 s, refuses the read, the list or the write, or answers
404 to both read and write, as a load balancer does for a host it no longer routes. The storage service logs
`Internal storage unreachable: cannot read or write <object>` when the check starts failing.

While the check fails, the storage Pod is not ready, so it leaves the DNS answer of the storage service's headless
Service. Core, applications and func-job keep calling it over the gRPC connections they already hold, until those
disconnect. A starting storage Pod does not pass its startup probe either: with the chart's defaults, Kubernetes
restarts its `storage` container after 15 failed probes, 10 s apart. The storage service's gRPC health reports the
same check. Core and applications show it as `dependencies.storage` in their `/actuator/health`, which their startup
probes read. So core and applications fail their startup probes too, and Kubernetes restarts their containers when the
probes' budget runs out: with the chart's defaults, 180 failed probes for core and 60 for applications, 10 s apart.

Before its first link, core's migration of file links reads the storage service's gRPC health every 5 s until it
reports healthy. After that, the migration does not check it again. So when the internal storage is already
unreachable as the migration starts, core waits and marks no file `MISSING`. An outage that starts later can still
mark files `MISSING`. See
[The upgrade moves file links to the storage service](#the-upgrade-moves-file-links-to-the-storage-service).

The storage service writes each file at `<file id>/<file name>` under the location, and records only the file's
name. To move ODM's internal storage to another bucket or prefix, copy its objects there, change the location and
restart the storage service. The database needs no change. The files the upgrade copies go to
`<file id>/<file name>` too, those already inside the location included, so they move with it, as
[The upgrade copies ODM's files into the internal location](#the-upgrade-copies-odms-files-into-the-internal-location)
says.

### The upgrade moves file links to the storage service

After every start, core moves the file links that ODM 1.65 and earlier stored to the storage service. It runs the
migration on a thread of its own and reports ready at once, so the upgrade's rollout does not wait for it. On a large
instance the migration may take hours. A fresh installation has no such links, and its scan finds none.

The migration runs in 3 steps:

1. Core renames the mark `genestack.managed:data` to `File copy stored` on every file, as
   [The upgrade copies ODM's files into the internal location](#the-upgrade-copies-odms-files-into-the-internal-location)
   explains. It walks table `genestack.SimpleMetainfo` in batches of 10,000 objectIds, one transaction each, and
   re-indexes the renamed files and their tasks in Solr. A file with both keys keeps `File copy stored` and loses
   the other. Table `genestack.FileLinkMigrationScan` keeps the objectId the rename reached, in
   `lastRenamedObjectId`. A restart of core resumes the rename there. Once the rename ends, no later start renames
   again.
2. This release does not include step 2, the removal of hidden attachments (BIA-310). When it ships, it runs
   between steps 1 and 3.
3. Core moves the file links: it scans `genestack.SimpleMetainfo`, then registers each link with the storage
   service.

In step 3, core first scans table `genestack.SimpleMetainfo` in batches of 10,000 objectIds. It lists the links it
finds in table `genestack.FileLinkMigration`, one row per distinct value:

- the links in `genestack.url:data`, `genestack:metadata$Source` and `genestack.url:annotations`;
- the `s3://` URLs in `genestack.location:*`.

Template attributes keep their links. Each batch is one transaction, and table `genestack.FileLinkMigrationScan`
keeps the objectId the scan reached. A restart of core resumes the scan there. Once the scan ends, no later start
scans again.

Then core registers each row's link with the storage service:

- An `s3://` link inside `genestack.storage.internal.location` is copied as a new internal file, at
  `<file id>/<file name>` in the location. So is an `s3://` link outside the location that an object marked
  `File copy stored` holds in `genestack.url:data` or `genestack:metadata$Source`, those step 1 marked included, in
  every value that holds the link, of any object and in any key. The original stays. See
  [The upgrade copies ODM's files into the internal location](#the-upgrade-copies-odms-files-into-the-internal-location).
- Core's garbage collector deletes such a copy only with an object marked `File copy stored`, a mark step 1 gives
  the objects marked `genestack.managed:data`, as
  [The upgrade copies ODM's files into the internal location](#the-upgrade-copies-odms-files-into-the-internal-location)
  says.
- Any other link becomes an external file, as an import by link makes it. So does an `ftp://` link, such as the
  annotations of a reference genome from Ensembl's default link, `ftp://ftp.ensembl.org/...`.
- When the storage service reads or copies the file, internal or external, the file is `AVAILABLE`, checked when
  core moved its link.
- A link whose file is gone or unreadable becomes a file too, with availability `MISSING` or `UNREACHABLE`, so its
  bucket and key stay recorded.
- A `raw:`, `storage:` or `localfile:` link stays as it is, and its row goes.

Core then replaces the link with the file's id, and re-indexes in Solr the objects that held it and their tasks.
Before the first link, core waits for the storage service as long as it takes. A call that finds the storage service
unavailable is retried 3 times, then fails its link. When the migration stops on another error, such as a lost
database connection, core logs `Moving the file links stored before ODM 1.66 failed, starting again in 60 s`. A
new run of the migration starts 60 s later, where the last one stopped.

Core logs the migration's progress:

- `Core holds its queued tasks and its garbage collector until the file links stored before ODM 1.66 are moved:
  GET /frontend/endpoint/actuator/filelinkmigration shows the progress`, at start, when core holds them;
- `Renaming 'genestack.managed:data' to 'File copy stored' in SimpleMetainfo: objectIds <first> to <last>, <n> per
  batch`, when step 1 starts;
- `Renaming 'genestack.managed:data': objectId <n> of <max>, <n> files renamed`, at most every 30 s while it renames;
- `Renaming done: <n> files' 'genestack.managed:data' became 'File copy stored'`, when step 1 ends;
- `Scanning SimpleMetainfo for the file links stored before ODM 1.66: objectIds <first> to <last>, <n> per batch`,
  when the scan starts;
- `File link scan: objectId <n> of <max>, <n> links found in <n> values`, at most every 30 s while it scans;
- `File link scan done: <n> links of the files marked 'File copy stored' are ODM's own files`, when the scan ends;
- `Moving <n> file links stored before ODM 1.66 to the storage service. ODM's own files are those of the files marked
  'File copy stored': the storage service copies those outside its internal location into it`, when the scan has
  found links to move;
- `Waiting for the storage service to move the file links stored before ODM 1.66, for <n> s`, every minute while
  the storage service does not answer;
- `File links: <done> of <total> rows done`, after every 500 rows;
- `The file links stored before ODM 1.66 are moved: core starts its queued tasks and its garbage collector`, when
  the migration is done.

Until the migration is done:

- Core starts no task. The tasks queued at the upgrade, and the tasks users start meanwhile, such as initialization,
  export and download tasks, stay queued. Core starts them when the migration is done.
- Core's garbage collector skips its passes, so the files of removed objects stay in their storage until then.
- A file whose link has not moved yet may fail to read. An attached file that holds a 1.65 link fails to load.
  Creating an initialization task for such a file can fail, since core reads the file to create the task.

The migration is done when the rename and the scan have ended and core has tried each row once. A link that failed
does not keep it from being done. At a later start, core holds no task and no garbage collection when the rename and
the scan have ended and every row left failed at an earlier start. It retries those rows in the background.

`GET /frontend/endpoint/actuator/filelinkmigration` shows the migration's progress. Like the health check, it needs
no login. It shows counts, and in `error` why the migration is not done yet. A link that fails goes to its row of
`genestack.FileLinkMigration`, never to `error`. Applications relays core's answer, and answers 503 with an `error`
field when core does not answer.

| Field | Value |
| --- | --- |
| `state` | `NOT_STARTED` until the migration starts, `RENAMING` during step 1, `SCANNING` and `MIGRATING` during step 3, then `DONE`. A start after the rename ended skips `RENAMING`, and one after the scan ended skips `SCANNING` |
| `scannedObjectId` | The objectId the current pass reached: the rename's during `RENAMING`, else the scan's |
| `maxObjectId` | The largest objectId the current pass reads to |
| `rows` | The rows of `genestack.FileLinkMigration` this run moves, found by the scan or left by an earlier run. 0 while core renames or scans |
| `migrated` | The rows moved to the storage service in this run, those whose file is `MISSING` or `UNREACHABLE` included |
| `failed` | The rows that failed in this run and stay in `genestack.FileLinkMigration`, such as a link no storage covers. A link whose file is gone or unreadable counts in `migrated`, except a link inside `genestack.storage.internal.location` whose read is refused or fails, and a link whose copy into it is refused or fails |
| `kept` | The rows whose link stays as it is, such as a `raw:` link, in this run |
| `startedAt`, `finishedAt` | When this run started, and when it was done. Absent until then |
| `error` | `waiting for the storage service since <instant>` while core waits for it, with an ISO-8601 UTC time such as `2026-11-17T10:00:00.123Z`. Otherwise the failure of the last run that failed since core started, as `<class>: <message>`, such as `SQLException: Lock wait timeout exceeded`. Absent when there is neither, and once `DONE` |

The counts are per run. A run that fails starts again 60 s later, and counts from 0. `error` keeps its failure until
a run is `DONE`.

A link whose file is gone or unreadable moves to the storage service, which registers the file with an availability:

- `MISSING` when the store answers that there is no such file, such as a 404 or an FTP server's missing file or
  directory, or DNS knows no host of an `http(s)://` or `ftp://` link. An `s3://` link inside `genestack.storage.internal.location` whose object is gone becomes an internal file
  with availability `MISSING`, and so does a link the upgrade copies whose object is gone from the old bucket.
- `UNREACHABLE` when the store refuses the read, with 403 or 401, or fails on the way, such as a timeout, a host
  that gives rclone no answer within 60 s, or throttling. Inside `genestack.storage.internal.location` such a link
  fails instead: the storage service reads ODM's bucket with its own credentials. A link the upgrade copies fails
  too.

Such a file has size -1 and no other metadata, and the storage service logs one WARN line for it. It stays
unreadable until the store gives it. The storage service's scheduled availability check reads each file again,
internal and external together, the least recently checked first. It reads an internal file at
`<file id>/<file name>` in `genestack.storage.internal.location`. Two chart keys set it:

- `storage.files."/app/config/application.yaml".genestack.storage.availabilityCheck.cron`: when the check
  runs, a Spring cron expression. Default `0 0 2 * * *`, daily at 02:00.
- `storage.files."/app/config/application.yaml".genestack.storage.availabilityCheck.batchSize`: how many
  files one run reads, internal and external together. Default `1000`.

A pass over every file takes as many runs as the storage service has files, internal and external, divided by
`batchSize`. The first check that finds such a file records its metadata, and the file becomes `AVAILABLE`. That
includes an internal file whose object is put at its `<file id>/<file name>`.

A link fails when no storage covers its bucket or host, the storage service refuses it, such as a `file://` link
outside `/local_data` or an `ftp://` link with user info, or rclone is down or answers another error. A
`genestack.location:*` value that holds several URLs, such as a FASTA file and its quality file, fails too: a storage
file names one file. A failed link keeps its old value, and its row stays in the table with `error` and `attempts`.
Core logs one WARN line per failed link, then a summary:
`File links stored before ODM 1.66: <n> migrated, <n> failed, <n> kept as they are. Of those migrated, <n> are ODM's
own files, <n> became internal files and <n> external ones; <n> files' 'genestack.managed:data' became 'File copy
stored'. SELECT value, error, attempts, objects FROM FileLinkMigration lists the failed ones`. An attached file whose
link failed stays unreadable until its link moves. Every later start of core retries the rows left.

Before the upgrade, make `genestack.storage.storages` cover every bucket the old links name, with credentials that
can read it. An `"[*]"` entry covers every bucket that has no entry of its own. Old `file://` links must lie under
`genestack.storage.local-roots`. Old `ftp://` links need no entry, but the storage service's Pod must reach their
servers, as [`ftp://` links are read as `anonymous`](#ftp-links-are-read-as-anonymous) says. Give the internal
location room for a copy of every file the upgrade copies, those already inside it included: the originals stay.

After the upgrade:

1. Watch the migration until `state` is `DONE`. `error` shows what it waits for or what failed last:

    ```shell
    curl https://<odm-host>/frontend/endpoint/actuator/filelinkmigration
    ```

    Then read core's summary line, `File links stored before ODM 1.66: ...`. Its counts are this run's rows of
    `genestack.FileLinkMigration`, one per distinct value:

    - `migrated`, `failed` and `kept`: as in the endpoint's fields of the same names;
    - `ODM's own files`: the migrated rows whose link an object marked `File copy stored` holds in
      `genestack.url:data` or `genestack:metadata$Source`, the objects step 1 marked included;
    - `internal files`: the migrated rows that became internal files: the copies of ODM's own `s3://` links, and the
      links inside `genestack.storage.internal.location`. Core copies only `s3://` links;
    - `external ones`: the other migrated rows, an `https://` link of ODM's own files among them;
    - the last number: the files whose `genestack.managed:data` step 1 of this run renamed to `File copy stored`, or
      dropped when the file had both keys. 0 when an earlier start ended the rename.

2. List the links that failed. Once `state` is `DONE`, the rows left in the table are those links:

    ```sql
    SELECT value, error, attempts, objects FROM genestack.FileLinkMigration;
    ```

    No rows means every link moved. `error` holds the storage service's status and message, such as
    `FAILED_PRECONDITION No storage covers bucket <bucket>: genestack.storage.storages names none for it`. `objects`
    counts the values that held the link when the scan found it.

3. Fix the cause, such as a missing storage, then restart core:

    ```shell
    kubectl rollout restart -n <namespace> deployment/<release>-odm-core
    ```

    Core retries the rows left in the background, and holds no task meanwhile.

4. List the files that moved without their file, in the storage service's database, `storage`. External files:

    ```sql
    SELECT link, availability, checked_at FROM external_file WHERE availability IN ('MISSING', 'UNREACHABLE');
    ```

    Internal files, the links into ODM's bucket, or the old bucket the upgrade copies from, whose object was gone:

    ```sql
    SELECT CONCAT(i.file_id, '/', i.name) AS path, l.legacy_link, l.migrated, i.availability, i.checked_at
    FROM internal_file i LEFT JOIN legacy_internal_file l ON l.file_id = i.file_id
    WHERE i.availability IN ('MISSING', 'UNREACHABLE');
    ```

    `path` is the file's object, `<file id>/<file name>`, relative to `genestack.storage.internal.location`.
    `legacy_link` holds the 1.65 link the file was made from. `migrated` is `TRUE` when the upgrade copied the file's
    object, and `FALSE` when the object was gone. Both are `NULL` for a file uploaded or copied since 1.66. The
    other files the migration made, internal and external, were `AVAILABLE` when core moved their link, and
    `checked_at` holds that time until a scheduled check reads them. Both queries also list the files that a
    scheduled check found missing or unreachable since. When a storage's credentials made files `UNREACHABLE`, fix
    them in `genestack.storage.storages` and restart the storage service. The next check that finds such a file marks
    it `AVAILABLE`.

    The table `legacy_internal_file` keeps what the upgrade found for each 1.65 link that became an internal file:
    `legacy_link` and `migrated`. A scheduled check updates `internal_file.availability` only. To list them all:

    ```sql
    SELECT CONCAT(i.file_id, '/', i.name) AS path, l.legacy_link, l.migrated, i.availability
    FROM legacy_internal_file l JOIN internal_file i ON i.file_id = l.file_id;
    ```

The upgrade leaves the parameters of func-job's jobs as they are. Func-job marks every job running at the upgrade
FAILED, as at any start. `PUT /api/v1/jobs/{jobExecId}/restart` of a job started before 1.66 answers 409 with hint
A0010, `Job <id> started before ODM 1.66 and holds file links: start a new import`. Start a new import instead.

### The upgrade copies ODM's files into the internal location

The upgrade copies the files that ODM marked as its own before 1.66 into `genestack.storage.internal.location`.
Each becomes a new internal file there, at `<file id>/<file name>`, as a 1.66 upload does. `<file name>` is the last
segment of the old link. For example, `s3://<old bucket>/GSF1/a.tsv` becomes `s3://<bucket>/<file id>/a.tsv`, or
`s3://<bucket>/<prefix>/<file id>/a.tsv` when the location has a prefix. `<bucket>` is the location's bucket, the
old bucket or another. API responses and pages show the file's name, `a.tsv`, and no link. With the location built
from your 1.65 values, as above, every such file already lies inside it, and the upgrade still copies it. The
original stays at its old key.

No setting names the old bucket, and core does not look for it. 1.62 to 1.65 marked the objects of the files they
wrote into their bucket, such as uploads, with the metadata `File copy stored`, `true`. Their garbage collector
deleted the files in `genestack.url:data` and `genestack:metadata$Source` of such an object with it.

1.62's changeset `2025-06-24_ODM-12373_mark_attachments_as_managed_by_genestack` also marked every attached file it
found, visible or hidden, with `genestack.managed:data`, `true`. ODM-13114 renamed that key to `File copy stored` in
the code only, so no version read it. Since 1.54, every UI upload made an attached file, a hidden one for an
import. So on an instance that upgraded through 1.62, the uploads of 1.54 to 1.61 carry `genestack.managed:data`.

Step 1 renames `genestack.managed:data` to `File copy stored` on every file, before the scan. A file with both keys
keeps `File copy stored` and loses the other. So the scan reads only `File copy stored`, and core's garbage
collector deletes the copy with the object, the uploads of 1.54 to 1.61 included.

The scan collects the links of the values that objects marked `File copy stored` hold in `genestack.url:data` and
`genestack:metadata$Source`, their `url`, in table `genestack.FileLinkMigrationOdmLink`. It compares links by their
bytes. Outside `genestack.storage.internal.location`, core copies an `s3://` link when it is one of them. Every
value that holds the link, of any object, in `genestack.url:data`, `genestack:metadata$Source`,
`genestack.url:annotations` or `genestack.location:*`, gets the same copy.

For example, a GUI signal import made a hidden attachment, marked with one of the 2 keys, and wrote the same link on
the signal group and its matrix, in values of their own. All 3 now point at one copy. When the hidden attachment is
deleted, core's garbage collector deletes the copy, and the signal group loses its file. 1.62 to 1.65 deleted the
original in the same way when they had marked the attachment `File copy stored`, and kept it when the attachment
carried `genestack.managed:data`.

Inside `genestack.storage.internal.location`, core copies the object of every `s3://` link, marked or not. A file
outside the location, such as at the bucket's root when the location holds a folder, is copied only when a marked
object holds its link.

Every other link outside the location becomes an external file, read where it is, as any other link does. These
include:

- a link that no object marked with either key holds in `genestack.url:data` or `genestack:metadata$Source`;
- a link that marked objects hold only in another key, such as `genestack.url:annotations`;
- a link written in other bytes than a marked object's, such as in another encoding or with its scheme in another
  case, even when it names the same file. It reads the original in the old bucket;
- data files imported by link from the old bucket, unless a marked object holds the same link.

For each link that core copies:

- The storage service copies the object, then records the internal file, `AVAILABLE`, with the old link. The call
  lasts as long as its wait for a copy slot and the copy, at most 1 hour together. A call can get its slot with just
  over 10 minutes left, so a long copy can run out of time. The longest copy seen, 14,225,900,189 bytes, took 272 s.
- rclone copies with its default settings. To S3 a copy holds 4 upload parts of 5 MiB, about 20 MiB, plus a 16 MiB
  read-ahead buffer. On a dev restore, 8 copies at once, each in one stream with no read-ahead buffer, outgrew
  rclone's `500Mi` limit. A file stored with Content-Type `multipart/form-data` is copied as
  `application/octet-stream` when the copy streams it.
- The storage service runs at most 4 copies at once, the migration's and those of attachment imports together, so a
  large bucket takes longer. The key
  `storage.files."/app/config/application.yaml".genestack.storage.rclone.maxCopies` sets the number, default `4`.
  Raising it needs more memory for rclone, `storage.rclone.resources.limits.memory`, default `1536Mi`, which
  covers 4 copies with room.
- A copied link gets one internal file. A restart of core, or a second value with the same link, of any object and
  in any key, gets the same file. When core moves 2 values with the same link at once, both copy the object, and
  the storage service deletes the second copy.
- An object that is gone becomes an internal file with availability `MISSING`, and nothing is copied.
- A link whose last segment is not a valid file name, by the rule for uploads in
  [Storage errors answer distinct HTTP statuses](#storage-errors-answer-distinct-http-statuses), fails before any
  copy. It keeps its old value.
- A copy that the store refuses, or that fails, fails the link and leaves nothing in the location. Core first
  retries it 3 times when the storage service is unavailable. The link keeps its old value, its row stays in
  `genestack.FileLinkMigration` with its error, and the next start of core retries it.
- A copy that outlasts the hour, its wait for a slot included, is stopped, and core does not start it again until
  its next start. Each start copies from the beginning, so a file whose copy takes longer than an hour never moves.
- When rclone does not report that a stopped or failed copy has ended, the link fails, and the partial copy stays in
  the location until a later start of the storage service removes it.

Core's garbage collector deletes a copy as it deletes a 1.66 upload, and leaves the original. It deletes the copy
only with an object marked `File copy stored` that holds it in `genestack.url:data` or `genestack:metadata$Source`.
That object is one 1.62 to 1.65 marked, such as an upload, or one whose `genestack.managed:data` the upgrade
renamed, such as an upload of 1.54 to 1.61. The other objects that hold the copy then lose their file. 1.62 to 1.65
did the same with the originals of the objects they marked `File copy stored`. They kept the files of the objects
marked `genestack.managed:data`, since their collector read only `File copy stored`. 1.66 deletes those copies with
their objects, as 1.59 to 1.61 deleted the files of attachments with them. The copies of links that no marked
object holds, inside the location, stay there when their objects are deleted, as their originals stayed in 1.65.

The upgrade deletes no original, inside the location or in the old bucket. A later release deletes the originals
(BIA-301). Core copies none of these:

- the files of `https://` links into the old bucket, which stay external files and still read it there;
- the files of the `s3://` links outside `genestack.storage.internal.location` that no object marked
  `File copy stored` or `genestack.managed:data` holds in `genestack.url:data` or `genestack:metadata$Source`. They
  stay external files and still read their bucket;
- objects that no link points to;
- data files that gui-importer listed as free text in the sample attribute `Data Files / Raw`, since the scan reads
  only file links.

Before the upgrade:

- Make the storage that covers the old bucket in `genestack.storage.storages` able to read it: the entry named after
  the bucket, else `"[*]"`. Keep its credentials after the upgrade: the links core does not copy read the old bucket
  through it.
- Give the internal location room for the copies: as much again as the objects of the `s3://` links inside the
  location, and of the marked objects' `s3://` links outside it. The originals stay until a later release deletes
  them.
- Expect the migration to last longer by the time of the copies, which grows with the size of those files. Core
  holds its queued tasks and its garbage collector until it has tried every link once.

### The storage service is a native image

The storage service's image, `genestack/storage`, runs a GraalVM native binary in place of a JVM. The image's
entrypoint passes it `-XX:+ExitOnOutOfMemoryError`. The heap's default maximum is 80% of the container's memory, and
direct memory may grow to the heap's maximum. The binary exits at its first heap `OutOfMemoryError`, as the JVM
services do, and Kubernetes restarts it.

Under ODM's functional tests, with a 128 MiB heap, the binary idled at 42 to 50 MiB, peaked at 121 MiB and started in
0.17 s. The chart requests 128Mi of memory for the `storage` container and limits it to 384Mi.

The native image differs from ODM's JVM services:

- `storage.envVars` takes no `JAVA_OPTS`, `JAVA_ARGS`, `JAVA_HEAP_DEPENDS_ON_RAM`, `JAVA_DEBUG_*` or
  `JAVA_JMX_*`: the image has no `entrypoint.sh` to read them.
- `storage.service` has no `debug` or `jmx` key, and the Pod opens no debug or JMX port.
- The actuator's metrics include no JVM garbage collection metrics.
- Spring fixes its conditional beans when the image is built. A setting such as `spring.flyway.enabled` in
  `storage.files` has no effect.
- A failure at start prints plain text to the log, in place of one JSON line.

### Each file in ODM's bucket gets a folder of its own

The storage service picks the path of every file it writes into ODM's bucket, uploads and imported copies alike:
`<file id>/<file name>` under `genestack.storage.internal.location`. `<file id>` is the storage service's id of the
file, so no write replaces a file.

Before 1.66, ODM wrote attachments to `<study>/<file name>`, and UI imports and multipart signal, cell and metadata
imports to `<study>/<timestamp>/<file name>`. A UI attachment replaced a file of the same name. The upgrade copies
to `<file id>/<file name>` every `s3://` link inside the location, and outside it only the links of objects marked
`File copy stored` or `genestack.managed:data`, as
[The upgrade copies ODM's files into the internal location](#the-upgrade-copies-odms-files-into-the-internal-location)
says. It leaves the originals at their old paths.

When the study already has an attached file of the same name:

- An attachment import, `POST /api/v1/jobs/import/file` or `POST /api/v1/jobs/import/file/multipart`, answers 409
  "A file with this name is already attached to the study."
- A UI upload adds a version, or replaces the attached file when versioning is off.

Two attachment imports of one name into one study that run at the same time can both pass the 409 check. The second
then becomes a version of the first, or replaces it when versioning is off.

### `file://` links must lie under `/local_data`

A `file://` link must now lie under one of the directories in `genestack.storage.local-roots` of the storage
service's configuration, `/local_data` by default. The chart mounts `externalVolumes` at `/local_data`.

The storage service also refuses a link with a `..` segment, and a path that goes through or to a symbolic link,
even one that points inside a root. rclone 1.76 follows symbolic links whatever its options say. An import with a
refused `file://` link answers 400. Replace symbolic links on the volume with the files or directories they point to.

### `s3://` links into ODM's internal location are refused

The storage service refuses every `s3://` link inside `genestack.storage.internal.location`. Only uploads, copies and
the upgrade put files there, and ODM refers to them by their ids. These fail on such a link:

- An import by link answers 400, and creates no job.
- An export of the file fails.
- A download task of the file fails.
- A metadata replace on an object that holds the link fails, and writes none of its values.

With the location built from the 1.65 values, as above, every file 1.65 stored in ODM's bucket lies inside it. The
upgrade copies every `s3://` link inside the location to a new internal file, as
[The upgrade moves file links to the storage service](#the-upgrade-moves-file-links-to-the-storage-service) says,
so those files keep working once their links have moved. An import by link and a metadata replace with their 1.65 links
fail, before the migration and after it. Core holds export and download tasks until the migration is done. A file
whose link fails to move keeps its 1.65 link, and these calls fail on it until a later start of core moves it.
Outside the location, the upgrade copies only the links of objects marked `File copy stored` or
`genestack.managed:data`, as
[The upgrade copies ODM's files into the internal location](#the-upgrade-copies-odms-files-into-the-internal-location)
says.

To import an object another tool put inside the location, copy it to another bucket and import it from there.

For `s3://` links, the rule gives each object inside the location at most one id, that of its internal file. API
responses and pages show an internal file's name and no link into the location, so a move of the location changes
nothing they show.

The rule does not cover `http(s)://` links. When the store serves an object in the location over HTTP without
credentials, as a public MinIO or S3 bucket does, the storage service records its `http(s)://` URL as an external
file, as it records any other HTTP link. That file keeps its URL after a move, and an object the storage service
wrote then has a second id.

### `http(s)://` links to loopback and link-local hosts are refused

The storage service refuses an `http(s)://` link whose host is `localhost`, or is or resolves to a loopback,
link-local, any-local or multicast address, such as `127.0.0.1`, `::1` or `169.254.169.254`. An import with such a
link answers 400. The storage service checks the host on every call, so a file whose host name later resolves to
such an address fails too. Serve such files from a host with a routable address.

### `ftp://` links are read as `anonymous`

The storage service reads `ftp://host[:port]/path` links, as it reads `http(s)://` links. An import by link, or any
other request that takes a link, makes an external file. ODM never writes or deletes a file on an FTP server. The
storage service logs in as `anonymous`. It refuses a link with user info, any `@` before the host, such as
`user:pass@` or `anonymous@`. It also refuses a query or a fragment: write a `?` or `#` in a name as `%3F` or `%23`.
FTP needs no entry in `genestack.storage.storages`. As for `http(s)://`, the storage service refuses a host on a
loopback, link-local, any-local or multicast address. An import with a refused `ftp://` link answers 400. A download
from an offset sends the FTP command `REST`, and fails on a server that does not take it.

The storage service's Pod must open outbound FTP connections: to port 21, or the link's port, and to the server's
passive-mode data ports. Open them in your firewall or security groups. With `networkPolicy.enabled`, the chart's
NetworkPolicy `<release>-egress` leaves the storage service out, so it does not limit them.

### Storage errors answer distinct HTTP statuses

Imports, uploads, downloads, reference genome uploads and xrefset creation now answer the storage service's errors
as follows:

| Cause | HTTP status |
| --- | --- |
| The file does not exist, or the store refuses to read it | 404; imports add hint A0003 |
| A restarted attachment import of an uploaded file finds the upload gone, as below | 404; the job fails with hint A0012 |
| The link is malformed, a `file://` link lies outside the local roots or goes through a symbolic link, an `http(s)://` or `ftp://` link names a loopback or link-local host, an `ftp://` link has user info, a query or a fragment, or an `s3://` link points inside ODM's internal location | 400 |
| No storage in `genestack.storage.storages` covers the link's bucket or host, or the file's storage was removed from it | 400, naming the bucket or host |
| The name of an uploaded file, or the last segment of an attachment import's link, is empty, contains `/`, is `.` or `..`, has a control character, or exceeds 255 bytes | 400, before any job |
| The storage service, rclone or the store is unavailable, or the storage service does not answer a call within 120 seconds (the transfer of an upload or a download has no time limit) | 503; an import job that cannot open its file fails with hint A0011 |
| The store refuses a write, such as an upload to ODM's bucket, or any other error | 500 |

These answers changed:

| Request | Before 1.66 | From 1.66 |
| --- | --- | --- |
| An import with a link ODM cannot read | A job that fails with A0003 | 404 with hint A0003, and no job |
| An import whose job cannot open its file because the storage service is unavailable or does not answer within 120 seconds | A job that fails with A0003, 404 | A job that fails with A0011, 503; a missing or unreadable file still fails with A0003, 404 |
| An import with an `http(s)://` link to a loopback or link-local host | A job | 400, and no job |
| An import with an `s3://` link inside `genestack.storage.internal.location` | A job | 400, and no job |
| `POST /api/v1/reference-genomes` with an annotation link ODM cannot read | 400 | 404 |
| `POST /api/v1/reference-genomes` with an annotation source ODM cannot reach | 400 | 503 |
| `POST /api/v1/xrefsets` with a link ODM cannot read | 400 | 404 |

An `ftp://` annotation link of a reference genome now becomes an external file of the storage service, as any
other link does, and answers as the table says. The storage service reads it over FTP. 1.65 downloaded it over HTTP,
with `ftp://` rewritten to `http://`. A link with no readable file answers 404,
`The system couldn't access the url <link>. Please ensure the url is valid and that ODM has permission to access it. ...`.
When `ftp.ensembl.org` is unavailable, or the storage service does not answer within 120 seconds, the request
answers 503, `Reference genome cannot be imported due to ftp.ensembl.org can't be reached`.

`PUT /api/v1/jobs/{jobExecId}/restart` now restarts an attachment import. An import from a link,
`POST /api/v1/jobs/import/file`, copies the file again on a restart: ODM deletes the copy when it cannot make the
attached file from it. Once ODM has made the attached file, a restart copies nothing and reruns only the failed steps.
When an import of an uploaded file, `POST /api/v1/jobs/import/file/multipart`, fails as ODM makes the attached file,
ODM deletes the upload and its metadata file. A restart of that job then fails with hint A0012, 404,
`The uploaded file is gone, so this import cannot run again. Please upload the file again.` Upload the file again in
a new import.

### Search matches an internal file by its name

ODM 1.66 stores a storage service file id where it stored a link, in three metadata keys: `genestack.url:data`,
`genestack:metadata$Source` and `genestack.url:annotations`. With the id, the value holds an external file's link or
an internal file's name. Search indexes an external file's link as an external link, the type 1.65 gave every link
in these keys. So free-text search, a field filter and a facet on these keys find external files by link, as
in 1.65. Search indexes an internal file's name as a string: under the same key, the name gets a string field and
facet of its own, apart from the external links' field and facet. So a search no longer matches the link of a file in
ODM's internal storage, only its name. API responses show the link or the name.

## Version 1.65

!!! tip ""
    Helm chart version 1.65.0

## Version 1.64

!!! danger

    This version must be installed before proceeding with the next update.

!!! tip ""
    Helm chart version 1.64.0

### Genestack audit logs migration from MySQL to Clickhouse

This release migrates MySQL `genestack_audit` schema to ClickHouse `audit.Event` table and
removes `genestack_audit` schema from MySQL upon successful completion. Migration component responsible for it
is planned for a removal in the next release. As a result, this ODM version cannot be skipped during upgrades.

### Excluding audit events from tracking

It is now possible to exclude specific audit events from tracking if they are not needed, which saves disk space.
For example, you can exclude events related to data reads.

A configuration example is available in the `examples` directory of the Helm chart.

### Audit log retention period

!!! danger

    The retention period cannot be changed after installation. Set it before you install or upgrade to this version.

ODM keeps audit events in ClickHouse for a limited number of months and deletes older events automatically.
The default retention period is 12 months. To use a different one, set it in the Helm chart values:

```yaml
core:
  files:
    "/var/lib/genestack/properties/application.yaml":
      backend:
        clickhouse:
          audit:
            retentionMonths: 24
```
