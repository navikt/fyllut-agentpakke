# Applications and flow

## Application map

The team's namespaces are `skjemadigitalisering`, `fyllut-sendinn`,
`team-soknad`, and `teamserviceklage`. Use the names below to start searching;
check runtime labels or Nais manifests for variants and apps not listed here.

| App/service | Namespace | Role |
| --- | --- | --- |
| `skjemautfylling`, `skjemautfylling-preprod`, `skjemautfylling-preprod-alt`, `skjemautfylling-delingslenke` | `skjemadigitalisering` | FyllUt frontend/server variants. Match the service to the tested URL. |
| `fyllut-ettersending` | `skjemadigitalisering` | Ettersending entry point. |
| `skjemabygging` | `skjemadigitalisering` | Form builder (Skjemabygger). Publishes forms to `skjemautfylling-formio` and receives deploy notifications on `POST /notifications`. |
| `skjemabygging-proxy` | `skjemadigitalisering` | Runs in `dev-fss` and `prod-fss`. Forwards `/foersteside` to `foerstesidegenerator-q1` in `dev-fss` and `foerstesidegenerator` in `prod-fss`, both in `teamdokumenthandtering`. The `foerstesidegenerator` app in `dev-fss` is connected to Q2. Sends traces from `dev-fss` to `tempo.dev-gcp`. |
| `sendinn-preprod`, `sendinn-preprod-alt` | `skjemadigitalisering` | Send inn variants in `dev`, separate from `send-inn-frontend` in `team-soknad`. They call `forms-api` and use `skjemabygging-proxy` for `/foersteside`. |
| `send-inn-frontend` | `team-soknad` | Send inn entry point. |
| `innsending-api` | `team-soknad` | Submission state, attachments, sending, and archiving feedback. |
| `soknadsmottaker` | `team-soknad` | Receives submissions and publishes to Kafka. |
| `soknadsarkiverer` | `team-soknad` | Processes submissions and archives documents in Joark. |
| `forms-api` | `fyllut-sendinn` | Form definitions, translations, recipient addresses, and static PDFs. Port `8082`, metrics at `/actuator/prometheus`, ingresses `forms-api.intern.nav.no` and `forms-api.nav.no`. |
| `upload-convert-to-pdf` | `fyllut-sendinn` | File conversion. |
| `upload-convert-to-pdf-en` | `fyllut-sendinn` | English PDF conversion variant. Check the caller's routing rather than inferring the service from the selected language. |
| `tilbakemeldingsmottak-api`, `tilbakemeldingsmottak-frontend` | `teamserviceklage` | API and frontend for tilbakemeldingsmottak. |

## Submission flow

FyllUt, Send inn, and ettersending use `innsending-api` for submission handling.
The API sends to `soknadsmottaker`, which publishes to Kafka.
`soknadsarkiverer` processes the submission and archives it in Joark.
Archiving feedback returns to `innsending-api`.

Local status `Innsendt` confirms a different stage from completed archiving.
To check completion, correlate archiverer completion with archiving feedback
to the API for the same submission. This describes the submission flow, not
the separate tilbakemeldingsmottak flow.

## Integrations

Follow the relevant outgoing call or asynchronous message when the symptom
points beyond an app. Locate the dependency's service and namespace from runtime
telemetry or configuration rather than assuming it shares our namespace.

| System | Where it matters |
| --- | --- |
| ID-porten, TokenX, Azure | Login, token validation, and token exchange. |
| SAF | Lookup of previously archived submissions, including ettersending. |
| Joark | Document archiving through `soknadsarkiverer`. |
| Kafka | Submission messages, processing events, and archiving feedback. |
| PDF conversion, Cloud SQL, document storage | Upload, conversion, persistence, and attachment handling. |
| Foerstesidegenerator | Cover page generation in `teamdokumenthandtering` through `skjemabygging-proxy`. |
| Skjemabygger and `forms-api` | Form configuration and publishing. This is a separate flow from submitting a completed form. |

Neither `skjemabygging-proxy` nor `foerstesidegenerator` records request payloads
or `enhetsnummer` in Loki, Tempo, or Mimir. To find the `enhetsnummer` sent to
`/foersteside`, inspect the sender's application log from `coverPageService` in
`shared-backend`. Look for `Cover page for ... created successfully`. An omitted
`enhetsnummer` key means the value was `undefined`.

## Metric starting points

| Area | Names to look for |
| --- | --- |
| API submissions and operations | `innsendingapi_submissions_total`, often with `visningstype`; `innsendingapi_number_of_operations_total`, `innsendingapi_number_of_errors_total`. |
| API archiving checks | `innsendingapi_applications_absent_in_archive`, `innsendingapi_archiving_of_applications_failed`, `innsendingapi_applications_not_sent_in`. |
| Archiverer work and Joark | `soknadinnsending_gauge_tasks`, `soknadinnsending_gauge_tasks_given_up_on`, `soknadinnsending_latency_joark_operations`. |
| Foerstesidegenerator | `foersteside_pdf_generering_seconds_*` with labels `generator` and `resultat`, and `http_server_requests_seconds_*` for `foerstesidegenerator` and `foerstesidegenerator-q1`. |
| Node.js apps (OpenTelemetry) | `http_server_duration_milliseconds_*` (`http_status_code`, `http_method`) for incoming traffic; `http_client_duration_milliseconds_*` (`http_status_code`, `net_peer_name`) and `http_client_request_duration_seconds_*` (`http_response_status_code` or `error_type`, `server_address`) for outgoing calls. Applies to Node.js apps with Nais auto-instrumentation, such as `skjemautfylling`, `skjemabygging`, `skjemabygging-proxy`, `fyllut-ettersending`, `send-inn-frontend`, and `tilbakemeldingsmottak-frontend`. |
| `skjemabygging-proxy` | `http_request_duration_seconds_*` from `/internal/prometheus` with `path`, `method`, and `status_code`, in addition to the Node.js OpenTelemetry metrics above. |
| Deploy and base-image checks | `kube_pod_container_info` with `image_id` for rolled-out digests, `nodejs_version_info` with `version` for Node.js apps exposing `prom-client` (for apps without it, check Tempo's `process.runtime.version` resource attribute), `jvm_info` with `vendor` and `version` for JVM and base-image updates, and `application_ready_time_seconds` for Spring Boot startup time against the startup probe. |

Confirm metric types and labels before interpreting values. HTTP telemetry may
use Micrometer's `http_server_requests_seconds_*`, OpenTelemetry's
`http_server_request_duration_seconds_*` (JVM), or
`http_server_duration_milliseconds_*` (Node.js). Overlapping families can
describe the same traffic; do not add them together as independent requests.
