# Release notes

## Version 1.66

!!! tip ""
    Helm chart version 1.66.0

### nginx removed from the Helm chart

The Helm chart no longer deploys nginx in front of ODM. Its Ingress, named after the release, routes each path
straight to the Service that serves it: `/ui`, `/swagger`, `/user-docs`, `/mail` and `/mcp` to their Services, and
`/frontend` and `/api` to `applications`. The upgrade replaces the Ingress `<release>-nginx` with it.

`/frontend` holds the REST API of the UI and the pages of the UI before `/ui`. `/api` holds the public API, SCIM at
`/api/v1/scim` among it. nginx sent every path it did not route elsewhere to `applications`. The Ingress routes no
other path, `/` among them: the Ingress controller answers `404` to it.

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

The nginx example has two snippets. `nginx.org/location-snippets` streams uploads. `nginx.org/server-snippets` answers
`404` to the metrics nginx hid, see [Health and metrics](#health-and-metrics). So the controller must run with
`-enable-snippets`. That flag lets any Ingress on the controller, from any namespace, add raw nginx configuration.
Without it, remove both snippets from the example. To stream uploads then, set
`location-snippets: proxy_request_buffering off;` in the controller's ConfigMap: the controller then streams uploads
for every Ingress it serves. Without `nginx.org/server-snippets`, the Ingress routes the metrics to `applications`. The
example does not support the community ingress-nginx controller, which reached its end of life in March 2026. If your
controller in front of 1.65 was ingress-nginx, it ignores the example's `nginx.org/*` annotations and the chart's
default `nginx.org/add-header`. It gives ODM its defaults, a 1 MB limit on request bodies, 60 s timeouts and no security
headers: set their equivalents on that controller, or move to F5's NGINX Ingress Controller. With the example's
`blockedPaths: []`, it also routes the metrics to `applications`.

nginx answered `/` and the pages of the UI before `/ui` with a `301` redirect to their `/ui` pages, with the query
string kept. Nothing redirects them until ODM-13998 (redirects and compression in `applications`): they answer `404`.

| Path | nginx redirected to |
| --- | --- |
| `/` | `/ui` |
| `/frontend/endpoint/application/run/genestack/web` and `.../web/<page>` | `/ui` and `/ui/<page>` |
| `/frontend/endpoint/application/run/genestack/signin` and `.../signin/<page>` | `/ui/signin` and `/ui/signin/<page>` |
| `/frontend/endpoint/application/run/genestack/staticpages/privacy-notice.html` | `/ui/privacy-notice` |

The emails ODM sends for password recovery, email confirmation and API tokens link to these pages, such as
`.../genestack/signin/reset-password?token=...`. Their links answer `404` until ODM-13998, in emails sent before the
upgrade too. Such a link opens with its path replaced by the `/ui` page in the table, its query string kept.

nginx compressed its responses with gzip. `ui` and `user-docs` now compress their own. Nothing compresses the
responses of `applications`, the REST API among them, until ODM-13998.

`nginx.ingressScim` is gone: a separate host for SCIM is now an Ingress in `extraObjects`, see
[SCIM with Azure AD](single-sign-on/scim/azure.md). `nginx.developmentSettings` is gone. To serve the metrics through
the Ingress, as it did, set `ingress.blockedPaths: []`, see [Health and metrics](#health-and-metrics).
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
route `core`. It answers `404` to the paths in `ingress.blockedPaths`, as nginx did: the metrics of `applications`,
`/frontend/endpoint/actuator/prometheus`, and those of `core` through `applications`, `/frontend/endpoint/proxy`. The
AWS Load Balancer Controller answers them through the fixed-response action
`alb.ingress.kubernetes.io/actions.blocked`, which the chart adds. The nginx example sets `blockedPaths: []` and
answers them with `nginx.org/server-snippets`. Another controller looks for a Service named `blocked`, which does not
exist: block these paths in its own way.

`nginx.developmentSettings` served these metrics through the Ingress. To serve them now, set
`ingress.blockedPaths: []`, and remove `nginx.org/server-snippets` from the nginx example. Anyone who reaches the
Ingress then reads them.

With `networkPolicy.enabled`, the NetworkPolicy `<release>-ingress-routes` opens port 8080 of `applications`, its
actuator included, to any address: it has no `from`. With an ALB of target type `ip`, any host in the VPC that reaches
the pod's IP address reaches the actuator, its metrics among it. Port 8080 of `core` stays closed to the Ingress
controller, so an Ingress of your own to `core` needs a NetworkPolicy of your own too.

### odm-sdk

odm-sdk 1.66 finds the server with `/frontend/endpoint/isAlive`, in place of `/frontend/endpoint/actuator/health`.
`/frontend/endpoint/isAlive` answers `200` with the body `true`, to any method, without sign-in. `applications` still
serves `/frontend/endpoint/actuator/health` through the Ingress, so an older odm-sdk keeps working.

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
