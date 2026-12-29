# Release notes

## Version 1.66

!!! tip ""
    Helm chart version 1.66.0

### MySQL classic hashing Job removed

The Helm chart no longer has the Job `<release>-mysql-uninstall-classic-hashing` and the value
`mysql.uninstallClassicHashing`. Upgrade to 1.65 first, see [Version 1.65](#version-165).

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

The emails ODM sends for password recovery, email confirmation and API tokens now link straight to
`/ui/signin/reset-password`, `/ui/signin/confirm-email/<code>` and `/ui/profile`, under `mail.frontend.url`. Emails
sent before the upgrade link to the old pages, such as `.../genestack/signin/reset-password?token=...`. The redirect
keeps those links working.

nginx compressed its responses with gzip. `ui`, `user-docs` and `applications` now compress their own. `applications`
compresses HTML, XML, JSON, text, CSS and JavaScript responses of 2 KB or more, Spring Boot's defaults. nginx also
compressed `application/octet-stream` responses, which `applications` sends uncompressed.

`nginx.ingressScim` is gone: a separate host for SCIM is now an Ingress in `extraObjects`, see
[SCIM with Azure AD](single-sign-on/scim/azure.md). `nginx.developmentSettings` is gone. The Ingress does not
route the metrics it let through, see [Health and metrics](#health-and-metrics).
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

The actuators of `applications` and `core`, their health checks and Prometheus metrics, move to `/actuator` on port
8080, Spring Boot's default. In 1.65 they were at `/frontend/endpoint/actuator` and `/backend/endpoint/actuator`. The
chart's probes, ServiceMonitors and fluent-bit inputs call `/actuator/health` and `/actuator/prometheus`. A probe,
ServiceMonitor or scrape job of your own must call the new paths.

`core` serves its API at the root of port 8080: its `/backend` context path and `/endpoint` servlet path are gone.
Calls of your own to `<release>-core:8080/backend/endpoint/...` must drop `/backend/endpoint`. `frontend.backend.url`,
where `applications` calls `core`, keeps its value, `http://<release>-core:8080`. `clickhouse-helper odm readonly`
calls `/backend/endpoint/clickhouse-flags` and exits with `0` on the `404` it now gets, so it no longer sets the
ClickHouse read-only flag. [ClickHouse Shard Addition](clickhouse/shard-addition.md) calls `core` directly instead.

The Ingress routes `/`, `/frontend` and `/api` to `applications`, so it routes neither actuator. In 1.65 nginx routed
the actuator of `applications` through `/frontend`, its health included. Unless `nginx.developmentSettings` was set,
it answered `404` to the metrics of `applications` and to `/frontend/endpoint/proxy`, which returned the metrics of
`core` through `applications`. `/frontend/endpoint/proxy` is gone. A monitor outside the cluster that checks
`/frontend/endpoint/actuator/health` must check `/frontend/endpoint/isAlive` instead.

With `networkPolicy.enabled`, the NetworkPolicy `<release>-ingress-routes` opens port 8080 of `applications`, its
actuator included, to any address: it has no `from`. With an ALB of target type `ip`, any host in the VPC that reaches
the pod's IP address reaches the actuator, its metrics among it. Port 8080 of `core` stays closed to the Ingress
controller, so an Ingress of your own to `core` needs a NetworkPolicy of your own too.

### odm-sdk

odm-sdk 1.66 finds the server with `/frontend/endpoint/isAlive`, in place of `/frontend/endpoint/actuator/health`.
`/frontend/endpoint/isAlive` answers `200` with the body `true`, to any method, without sign-in. `applications` no
longer serves `/frontend/endpoint/actuator/health`, so odm-sdk before 1.66 does not find a 1.66 server: it fails with
`Could not connect to host`. Upgrade odm-sdk to 1.66 with the server.

### The storage service replaces the rclone Deployment

!!! danger

    After the upgrade, core moves the file links of earlier versions to the storage service in the background, which
    may take hours on a large instance. Until a file's link has moved, the file may fail to read. Before you upgrade,
    make the storage service's storages cover every bucket the old links name. The internal location needs room for a
    second copy of ODM's own files. See
    [The upgrade moves file links to the storage service](#the-upgrade-moves-file-links-to-the-storage-service).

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

`genestack.storage.internal.location` is required. Build it from your 1.65 values: `s3://`, the bucket that
`frontend.aws.bucket` named, then `/` and `frontend.aws.pathInBucket` if you set one, such as `s3://main` for a MinIO
bucket named `main`. `s3://` is the only scheme the storage service accepts. It does not start when the location is
missing, malformed or of another scheme, or when `genestack.storage.storages.s3` has neither an entry named after its
bucket nor `"[*]"`.

The storage service's health check reads the object `<location>/.health/storage-service`, and writes it when it is
missing. So the credentials of the storage that covers the location's bucket need `s3:GetObject` and `s3:PutObject`
on that object, and `s3:ListBucket` on the bucket. The check fails when the store refuses one of these calls or does
not answer within 2 s. The storage service then logs `Internal storage unreachable: cannot read or write <object>`,
and its Pod is not ready. A storage, core or applications container that starts meanwhile fails its startup probe.
Kubernetes restarts it once the probe's failures run out: 15 for storage, 180 for core and 60 for applications, 10 s
apart.

### The upgrade moves file links to the storage service

ODM 1.66 refers to files by the storage service's ids, where 1.65 and earlier stored links. After every start, core
moves those links to the storage service in the background, and reports ready at once. A fresh installation has no
links to move.

Core lists the links in `genestack.url:data`, `genestack:metadata$Source` and `genestack.url:annotations`, and the
`s3://` URLs in `genestack.location:*`, in table `genestack.FileLinkMigration`, one row per distinct value. It then
registers each link with the storage service and replaces it with the file's id:

- ODM's own files are copied to `<file id>/<file name>` in `genestack.storage.internal.location`, as new internal
  files. The originals stay.
- Every other link becomes an external file, read where it is through the storage that covers its bucket or host,
  as an import by link makes it.
- A link whose file is gone becomes a file with availability `MISSING`, and one whose read is refused or fails
  becomes `UNREACHABLE`. For ODM's own files, a refused or failed read fails the link instead.
- A `raw:`, `storage:` or `localfile:` link stays as it is.

ODM's own files are the `s3://` links inside the location, and the `s3://` links that an object marked
`File copy stored` or `genestack.managed:data` holds in `genestack.url:data` or `genestack:metadata$Source`. 1.62 to
1.65 marked their uploads `File copy stored`, and 1.62 marked every attached file `genestack.managed:data`, the
uploads of 1.54 to 1.61 included. The migration renames `genestack.managed:data` to `File copy stored`, so core's
garbage collector deletes a copy with its marked object, as it deletes a 1.66 upload. Neither the upgrade nor the
garbage collector deletes an original: a later release does (BIA-301).

The upgrade copies the files already inside the location too, and the copies lengthen the migration. The storage
service runs at most 4 copies at once, set by
`storage.files."/app/config/application.yaml".genestack.storage.rclone.maxCopies`. Attachment imports from a link
share these slots, so they wait while the migration copies. One that gets no slot within 20 minutes fails with
`No progress on file copying`: restart it once the migration is done. Raising the number needs more memory for
rclone, `storage.rclone.resources.limits.memory`, default `1536Mi`. A copy fails after 1 hour, its wait for a copy
slot included, so a file whose copy takes longer never moves.

Until core has tried every link once:

- Core starts no task. The tasks queued at the upgrade and those users start meanwhile stay queued.
- Core's garbage collector skips its passes.
- A file whose link has not moved yet may fail to read: an attached file fails to load, and creating an
  initialization task for it can fail.

`GET /frontend/endpoint/actuator/filelinkmigration` shows the progress, without login:

| Field | Value |
| --- | --- |
| `state` | `NOT_STARTED` until the migration starts, `RENAMING` while core renames `genestack.managed:data`, `SCANNING` while it lists the links, `MIGRATING` while it moves them, then `DONE` |
| `scannedObjectId`, `maxObjectId` | The objectId the rename or the scan reached, and the last one it reads |
| `rows` | The links this run moves. 0 while core renames or scans |
| `migrated` | The links moved, those whose file is `MISSING` or `UNREACHABLE` included |
| `failed` | The links that failed. They keep their old value, and their rows stay in `genestack.FileLinkMigration` |
| `kept` | The links that stay as they are, such as `raw:` links |
| `startedAt`, `finishedAt` | When this run started, and when it was done |
| `error` | `waiting for the storage service since <instant>`, or the last failure of a run as `<class>: <message>`, such as `SQLException: Lock wait timeout exceeded`. A failed link never shows here |

The counts are per run. A run that stops on an error starts again 60 s later, where the last one stopped, and counts
from 0.

At start, core logs `Core holds its queued tasks and its garbage collector until the file links stored before ODM
1.66 are moved: GET /frontend/endpoint/actuator/filelinkmigration shows the progress`. It logs one WARN line per
failed link and, when done, a summary starting `File links stored before ODM 1.66:` with the endpoint's counts.

A `MISSING` or `UNREACHABLE` file has size -1 and stays unreadable until the storage service's scheduled availability
check reads it and marks it `AVAILABLE`. Two chart keys set the check:

- `storage.files."/app/config/application.yaml".genestack.storage.availabilityCheck.cron`: a Spring cron
  expression. Default `0 0 2 * * *`, daily at 02:00.
- `storage.files."/app/config/application.yaml".genestack.storage.availabilityCheck.batchSize`: how many files,
  internal and external, one run reads, the least recently checked first. Default `1000`.

Before the upgrade:

- Make `genestack.storage.storages` cover every bucket the old links name, with credentials that can read it. An
  `"[*]"` entry covers every bucket that has no entry of its own. Keep the old buckets' credentials after the upgrade:
  external files read their originals there.
- Old `file://` links must lie under `genestack.storage.local-roots`, `/local_data` by default.
- Old `ftp://` links need no entry, but the storage service's Pod must reach their servers, see
  [`ftp://` links are read as `anonymous`](#ftp-links-are-read-as-anonymous).
- Give the internal location room for a second copy of ODM's own files.

After the upgrade:

1. Watch the migration until `state` is `DONE`. `error` shows what it waits for or what failed last:

    ```shell
    curl https://<odm-host>/frontend/endpoint/actuator/filelinkmigration
    ```

2. List the links that failed, the rows left once `state` is `DONE`:

    ```sql
    SELECT value, error, attempts, objects FROM genestack.FileLinkMigration;
    ```

    `error` holds the cause, such as
    `FAILED_PRECONDITION No storage covers bucket <bucket>: genestack.storage.storages names none for it`.

3. Fix the cause, such as a missing storage, then restart core. Each start of core retries the rows left in the
    background, and holds no task meanwhile:

    ```shell
    kubectl rollout restart -n <namespace> deployment/<release>-odm-core
    ```

4. List the files that moved without their file, in the storage service's database, `storage`. External files:

    ```sql
    SELECT link, availability, checked_at FROM external_file WHERE availability IN ('MISSING', 'UNREACHABLE');
    ```

    Internal files:

    ```sql
    SELECT CONCAT(i.file_id, '/', i.name) AS path, l.legacy_link, l.migrated, i.availability, i.checked_at
    FROM internal_file i LEFT JOIN legacy_internal_file l ON l.file_id = i.file_id
    WHERE i.availability IN ('MISSING', 'UNREACHABLE');
    ```

    `path` is the file's object, relative to `genestack.storage.internal.location`. `legacy_link` holds the 1.65
    link, and `migrated` is `FALSE` when its object was gone. Put the object at `path`, or fix a storage's
    credentials in `genestack.storage.storages` and restart the storage service. The next scheduled check that reads
    the file marks it `AVAILABLE`.

`PUT /api/v1/jobs/{jobExecId}/restart` now restarts an attachment import. For a job started before 1.66 it answers
409 with hint A0010: start a new import instead.

### The storage service is a native image

The storage service's image, `genestack/storage`, runs a GraalVM native binary in place of a JVM. The chart requests
128Mi of memory for its `storage` container and limits it to 384Mi. The heap's default maximum is 80% of the
container's memory, and direct memory may grow as large. The binary exits at its first heap `OutOfMemoryError`, and
Kubernetes restarts it. Unlike ODM's JVM services:

- `storage.envVars` takes no `JAVA_OPTS`, `JAVA_ARGS`, `JAVA_HEAP_DEPENDS_ON_RAM`, `JAVA_DEBUG_*` or `JAVA_JMX_*`.
- `storage.service` has no `debug` or `jmx` key, and the Pod opens no debug or JMX port.
- The actuator's metrics include no JVM garbage collection metrics.
- A setting that turns a Spring bean on or off, such as `spring.flyway.enabled` in `storage.files`, has no effect.
- A failure at start prints plain text to the log, in place of one JSON line.

### Each file in ODM's bucket gets a folder of its own

The storage service writes every file it puts into ODM's bucket, uploads and imported copies alike, at
`<file id>/<file name>` under `genestack.storage.internal.location`, and records only the file's name. `<file id>` is
the storage service's id of the file, so no write replaces a file. To move ODM's internal storage to another bucket
or prefix, copy its objects there, change the location and restart the storage service. The database needs no
change.

An attachment import, `POST /api/v1/jobs/import/file` or `POST /api/v1/jobs/import/file/multipart`, of a name the
study already has answers 409 "A file with this name is already attached to the study." A UI upload of such a name
adds a version, or replaces the attached file when versioning is off.

### `file://` links must lie under `/local_data`

A `file://` link must now lie under one of the directories in `genestack.storage.local-roots` of the storage
service's configuration, `/local_data` by default. The chart mounts `externalVolumes` at `/local_data`. The storage
service also refuses a link with a `..` segment, and a path that goes through or to a symbolic link, even one that
points inside a root. Replace symbolic links on the volume with the files or directories they point to.

### `s3://` links into ODM's internal location are refused

The storage service refuses every `s3://` link inside `genestack.storage.internal.location`, where only uploads,
copies and the upgrade put files. An import by link, an export, a download task and a metadata replace fail on such a
link, a 1.65 link included. So a file whose link fails to move keeps its 1.65 link, and its exports and download
tasks fail until a later start of core moves it. To import an object another tool put inside the location, copy it to
another bucket and import it from there. The rule does not cover `http(s)://` links, such as those of a public
bucket: such a link becomes an external file with an id of its own.

### `http(s)://` links to loopback and link-local hosts are refused

The storage service refuses an `http(s)://` link whose host is `localhost`, or is or resolves to a loopback,
link-local, any-local or multicast address, such as `127.0.0.1`, `::1` or `169.254.169.254`. It checks the host on
every call, so a file whose host name later resolves to such an address fails too. Serve such files from a host with
a routable address.

### `ftp://` links are read as `anonymous`

The storage service reads `ftp://host[:port]/path` links, as it reads `http(s)://` links, and logs in as
`anonymous`. FTP needs no entry in `genestack.storage.storages`. The storage service refuses a link with user info,
any `@` before the host, and a link with a query or a fragment: write a `?` or `#` in a name as `%3F` or `%23`. It
refuses loopback and link-local hosts as for `http(s)://`. A download from an offset sends the FTP command `REST`,
and fails on a server that does not take it.

The storage service's Pod must open outbound FTP connections: to port 21, or the link's port, and to the server's
passive-mode data ports. Open them in your firewall or security groups. With `networkPolicy.enabled`, the chart's
NetworkPolicy `<release>-egress` leaves the storage service out, so it does not limit them.

### Storage errors answer distinct HTTP statuses

Imports, uploads, downloads, reference genome uploads and xrefset creation answer the storage service's errors as
follows:

| Cause | HTTP status |
| --- | --- |
| The file does not exist, or the store refuses to read it | 404. An import adds hint A0003 and creates no job |
| A malformed link, or one the sections above say the storage service refuses | 400 |
| No storage in `genestack.storage.storages` covers the link's bucket or host, or the file's storage was removed from it | 400, naming the bucket or host |
| The name of an uploaded file, or the last segment of an attachment import's link, is empty, contains `/`, is `.` or `..`, has a control character, or exceeds 255 bytes | 400, before any job |
| The storage service, rclone or the store is unavailable, or the storage service does not answer a call within 120 s. An upload's or a download's transfer has no time limit | 503. An import job that cannot open its file fails with hint A0011 |
| The store refuses a write, such as an upload to ODM's bucket, or any other error | 500 |

Before 1.66, an import with a link ODM could not read, to a loopback or link-local host, or inside the internal
location made a job, which failed with A0003 for an unreadable link. These imports now make no job: an unreadable link
answers 404 with hint A0003, and the other two answer 400. A job that cannot reach the storage now fails with A0011,
503, where it failed with A0003, 404. `POST /api/v1/reference-genomes` and `POST /api/v1/xrefsets` answered 400 where
they now answer 404 or 503.

A reference genome's `ftp://` annotation link, such as Ensembl's default, is now read over FTP. 1.65 rewrote it to
`http://`. When `ftp.ensembl.org` is unavailable, the request answers 503,
`Reference genome cannot be imported due to ftp.ensembl.org can't be reached`.

### Search matches an internal file by its name

ODM 1.66 stores a storage service file id where 1.65 stored a link, in `genestack.url:data`,
`genestack:metadata$Source` and `genestack.url:annotations`. API responses show an external file's link or an
internal file's name. Search finds external files by link, as in 1.65. It indexes an internal file's name as a
string, in a field and facet of its own under the same key, so a search no longer matches the link of a file in ODM's
internal storage.

### Link-service removed

The Helm chart no longer deploys `link-service`. Core keeps the links between gene-transcript mapping xrefsets and
expression groups now. At the upgrade, core copies these links from the MySQL database `genestack_link`, then drops the
database. ODM used no other links of `genestack_link`, so core does not copy them.

The chart ignores a `linkService` section in your values. Remove it.

By default, core finds `genestack_link` on the server of its main database, with the same credentials. If
`genestack_link` is on another server, or has other credentials, set them for core. If core cannot read the links, it
does not start.

```yaml
core:
  files:
    "/var/lib/genestack/properties/application.yaml":
      backend:
        mysql:
          link:
            url: "jdbc:mysql://<EXTERNAL_MYSQL_HOST>/genestack_link?sslMode=disable&allowPublicKeyRetrieval=true&permitMysqlScheme"
            username: "<EXTERNAL_MYSQL_USER>"
            password: "<EXTERNAL_MYSQL_PASSWORD>"
```

To drop the database, the user needs the `DROP` privilege on it. Without it, core logs a warning and starts. Then drop
`genestack_link` yourself. The next release removes the `backend.mysql.link` settings.

Dashboards, alerts and log queries that select `link-service` no longer find anything.

## Version 1.65

!!! danger

    This version must be installed before proceeding with the next update.

!!! tip ""
    Helm chart version 1.65.0

### Removal of the legacy MySQL classic hashing component

Versions up to 1.64 install the MySQL component `classic_hashing`, which adds the MD5 and SHA1 functions that MySQL
dropped in 9.6. This release removes it with the Job `<release>-mysql-uninstall-classic-hashing`. The next release
no longer has this Job, so an instance that skips 1.65 keeps the component. As a result, this ODM version cannot be
skipped during upgrades.

### Known issue: the first upgrade to 1.65 can fail on the classic hashing Job

The Job `<release>-mysql-uninstall-classic-hashing` finishes in seconds, and Kubernetes deletes it 60 seconds later
(`ttlSecondsAfterFinished: 60`).

If you run `helm upgrade` with `--wait --wait-for-jobs` (or `wait_for_jobs = true` in the Terraform `helm_release`),
Helm checks the Job only after all ODM pods are ready. The pods of the new version take longer than that to start,
so the Job is already gone and the upgrade fails:

```text
Error: jobs.batch "<release>-mysql-uninstall-classic-hashing" not found
```

ODM itself is upgraded and running at this point. Run the same upgrade again: the pods are already ready, Helm finds
the Job before it is deleted, and the release ends as `deployed`.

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
