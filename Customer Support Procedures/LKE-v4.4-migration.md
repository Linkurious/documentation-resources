<!-- omit in toc -->

# Linkurious Enterprise migration to v4.4 guidelines

If you are planning to migrate your Linkurious Enterprise instance from an older version to v4.4,
this document will provide you extra details of what you need to take care or do for a successful upgrade.

<!-- omit in toc -->

# Table of contents

- [Requirements](#requirements)
- [General major changes](#general-major-changes)
  - [Node.js v26](#nodejs-v26)
  - [Express 5 for plugins](#express-5-for-plugins)
  - [Prometheus metrics replaced by OpenTelemetry](#prometheus-metrics-replaced-by-opentelemetry)
  - [Plugin Manager and CSV Importer plugins removed](#plugin-manager-and-csv-importer-plugins-removed)
  - [Neo4j 4.4 no longer supported](#neo4j-44-no-longer-supported)
  - [Memgraph 2.x no longer supported](#memgraph-2x-no-longer-supported)
  - [Embedded Elasticsearch removed](#embedded-elasticsearch-removed)
  - [Hardened Docker image](#hardened-docker-image)
  - [Older browsers no longer supported](#older-browsers-no-longer-supported)
  - [Copilot renamed to AI Agent](#copilot-renamed-to-ai-agent)

# Requirements

If you are updating from Linkurious Enterprise v4.1 or older, please also read the
[v4.2 migration guidelines](LKE-v4.2-migration.md) before updating.

Linkurious Enterprise v4.4 runs on Node.js v26. Before updating, check that your operating system
is still supported (see [Node.js v26](#nodejs-v26)).

Linkurious Enterprise v4.4 supports Neo4j 5 or newer versions that are not end-of-life.
If you use Neo4j 4.4 or older, plan to upgrade it (see [Neo4j 4.4 no longer supported](#neo4j-44-no-longer-supported)).

Linkurious Enterprise v4.4 supports Memgraph 3.0 or newer. If you use Memgraph 2.x, plan to upgrade it
(see [Memgraph 2.x no longer supported](#memgraph-2x-no-longer-supported)).

We strongly recommend backing-up your SQL database and your installation folder before updating Linkurious Enterprise.

# General major changes

## Node.js v26

In Linkurious Enterprise v4.4, the embedded Node.js runtime has been updated to v26.

**_Impacted clients:_**

- Clients running Linkurious Enterprise on macOS older than 13.5.
- Clients using custom plugins.

**_Benefits:_**

Up-to-date security fixes and performance improvements from the latest Node.js release.

**_Impacts:_**

Node.js v26 has the following [platform requirements](https://github.com/nodejs/node/blob/v26.x/BUILDING.md#platform-list):

| Operating system | Minimum version                              |
| ---------------- | -------------------------------------------- |
| Linux            | kernel >= 4.18 and glibc >= 2.28 (unchanged) |
| Windows          | Windows 10 / Windows Server 2016 (unchanged) |
| macOS            | 13.5 (Ventura)                               |

If your server runs macOS older than 13.5, upgrade the operating system before updating Linkurious Enterprise.

Plugins run on the Node.js runtime embedded in Linkurious Enterprise. If you use custom plugins,
check that they and their dependencies are compatible with Node.js v26 before updating
(see the [Node.js changelog](https://github.com/nodejs/node/blob/main/doc/changelogs/CHANGELOG_V26.md)
for breaking changes).

The Docker image is not affected: it already ships with the right Node.js version.

## Express 5 for plugins

In Linkurious Enterprise v4.4, the web framework used by the server and by the plugin host has been updated
from Express 4 to [Express 5](https://expressjs.com/en/guide/migrating-5.html).

**_Impacted clients:_**

- Clients using custom plugins that declare backend APIs (`backendFiles` in the plugin manifest).

**_Benefits:_**

- Up-to-date security fixes: Express 5 is the actively maintained release line, and Express 4 is reaching its end of life.

**_Impacts:_**

The router given to plugin backend files is created by Linkurious Enterprise. From v4.4 on, plugin routes run
on Express 5, even if the plugin ships its own copy of Express 4. Code written for Express 4 may fail to start
or behave differently. The main changes are:

| Area                         | Express 4                                             | Express 5                                                      |
| ---------------------------- | ----------------------------------------------------- | -------------------------------------------------------------- |
| Wildcard routes              | `/files/*`                                            | `/files/*splat` (the plugin fails to start otherwise)          |
| Optional route parameters    | `/items/:id?`                                         | `/items{/:id}` (the plugin fails to start otherwise)           |
| Regular expressions in paths | `/user/:id(\d+)`                                      | Not supported (the plugin fails to start)                      |
| Removed methods              | `req.param()`, `res.send(404)`, `res.json(obj, 500)`… | Error or wrong response when the route is called               |
| Query strings                | `?ids[]=1&ids[]=2` parsed as an array                 | Not parsed as an array anymore: the plugin may misbehave       |
| Request body                 | Empty object when there is no body                    | `undefined` with recent body parsers: the plugin may misbehave |

Check your custom plugins for these changes. For more details, see the [Express 5 migration guide](https://expressjs.com/en/guide/migrating-5.html).

A plugin with a legacy route syntax will build but fails to start. You will find a `PathError` in the
logs. For example`PathError: Missing parameter name at index 8: /files/*`.

## Prometheus metrics replaced by OpenTelemetry

In Linkurious Enterprise v4.4, the legacy Prometheus metrics exporter has been removed and replaced by
[OpenTelemetry](https://opentelemetry.io), the open standard for observability.

**_Impacted clients:_**

Clients who enabled metrics with the `metrics` key of the configuration file (`metrics.enabled: true`).

**_Benefits:_**

- Vendor-neutral telemetry: metrics can be scraped by Prometheus or pushed to any OpenTelemetry-compatible backend.
- New Linkurious Enterprise-specific metrics, such as graph query duration and data-source state.
- Distributed tracing, with trace identifiers added to Linkurious Enterprise logs.

**_Impacts:_**

The `metrics` configuration key is now removed: with no further action, metrics are no longer exposed after the update.

To restore them:

1. Set the `LKE_OTEL_ENABLED=true` environment variable. OpenTelemetry is configured through environment
   variables only, not through the configuration file.
2. If you are not using Docker, also set `OTEL_METRICS_EXPORTER=prometheus` and `OTEL_EXPORTER_PROMETHEUS_PORT=9400`
   to keep exposing metrics on the same `/metrics` endpoint and port as before.
   The Docker image already uses these defaults.
3. If you do not run an OpenTelemetry (OTLP) collector, set `OTEL_TRACES_EXPORTER=none` to disable trace export.

Most metric names have changed (for example, `nodejs_eventloop_lag_seconds` and `http_request_duration_seconds`
no longer exist). Update your Prometheus alerts and Grafana dashboards accordingly.

See the [Observability documentation](https://doc.linkurious.com/admin-manual/latest/observability/)
for the full configuration and the list of available metrics.

## Plugin Manager and CSV Importer plugins removed

In Linkurious Enterprise v4.4, the deprecated `plugin-manager` and `csv-importer` plugins are no longer
distributed. Both are replaced by built-in features:

| Removed plugin   | Built-in replacement                                                                           |
| ---------------- | ---------------------------------------------------------------------------------------------- |
| `plugin-manager` | The `Admin -> Plugins manager` page                                                            |
| `csv-importer`   | [CSV import](https://doc.linkurious.com/admin-manual/latest/import-csv/) with import templates |

**_Impacted clients:_**

- Clients using the Plugin Manager plugin. It was installed by default.
- Clients using the CSV Importer plugin.
- Clients listing `plugin-manager` or `csv-importer` in the `LKE_PLUGINS` environment variable.

**_Benefits:_**

The built-in features are maintained and released with Linkurious Enterprise, with no separate plugin to install or update.

**_Impacts:_**

`plugin-manager` is no longer part of the default `LKE_PLUGINS` value, and neither plugin can be installed
through `LKE_PLUGINS` anymore.

Plugins already installed are not removed by the update: their files stay in `<linkurious>/data/plugins`
and they keep running. To remove them:

1. Delete the `lke-plugin-plugin-manager-*.lke` and `lke-plugin-csv-importer-*.lke` files from
   `<linkurious>/data/plugins`.
2. Optionally, remove the `plugin-manager` and `csv-importer` entries from the `Plugins settings` field
   in `Admin -> Global configuration`. Settings of a removed plugin are ignored.
3. Remove `plugin-manager` and `csv-importer` from the `LKE_PLUGINS` environment variable, if set.

Users of the CSV Importer plugin should create [CSV import templates](https://doc.linkurious.com/admin-manual/latest/import-csv/)
to import their files.

## Neo4j 4.4 no longer supported

In Linkurious Enterprise v4.4, support for Neo4j 4.4 and older has ended. The lowest supported Neo4j version is now v5.

**_Impacted clients:_**

- Clients with a Neo4j 4.4 (or older) data source.

**_Benefits:_**

- Supported Neo4j versions are maintained and receive security fixes from Neo4j.

**_Impacts:_**

Neo4j 4.4 and older are end-of-life and are no longer supported:
deployments running Neo4j 4 must update to Neo4j 5 or newer versions that are not end-of-life.
In general, end-of-life Neo4j versions are not supported.

Since 2025, Neo4j has used calendar versioning, with a new release every month (`2025.01`, `2025.02`, …).
Each calendar release reaches end-of-life soon after the next one is out, while Neo4j 5.26, the last 5.x release,
is a long-term support (LTS) release. In practice, a supported deployment runs either Neo4j 5.26 LTS
or a recent calendar release (see the [Neo4j end-of-life dates](https://endoflife.date/neo4j)).

See the [Neo4j upgrade and migration guide](https://neo4j.com/docs/upgrade-migration-guide/current/).

## Memgraph 2.x no longer supported

In Linkurious Enterprise v4.4, support for Memgraph 2.x has ended. The lowest supported Memgraph version is now v3.0.0.

**_Impacted clients:_**

- Clients with a Memgraph 2.x data source.

**_Benefits:_**

- Supported Memgraph versions are maintained and receive security fixes from Memgraph.

**_Impacts:_**

Memgraph 2.x is no longer supported: deployments running Memgraph 2.x must update to Memgraph 3.0.0 or newer.

See the [Memgraph upgrade guide](https://memgraph.com/docs/database-management/upgrades).

## Embedded Elasticsearch removed

In Linkurious Enterprise v4.4, the embedded Elasticsearch runtime has been removed.

**_Impacted clients:_**

- Clients running any Linkurious Enterprise version except the Docker image without the `-es` suffix
- Clients using the embedded Elasticsearch runtime

**_Benefits:_**

- Reduced size of the Linkurious Enterprise installation and Docker image.
- Cleaner and independant update cycles for Linkurious Enterprise and Elasticsearch.

**_Impacts:_**

Embedded Elasticsearch is no longer an available search vendor option. Datasources configured with Embedded Elasticsearch now appear as regular Elasticsearch configuration with `host` `127.0.0.1` and `port` `9201`.

To restore the datasource configuration, you can either:

- Setup an external Elasticsearch server, see [how to configure it](https://doc.linkurious.com/admin-manual/latest/es-config/);
- Use another search engine provided for your graph vendor, see [the search option comparison](https://doc.linkurious.com/admin-manual/latest/search-options/);
- Disable search using the [No Search](https://doc.linkurious.com/admin-manual/latest/no-search/) option.

Notes:

- The data of the old embedded Elasticsearch at `<linkurious>/system/elasticsearch` is backed up during the update process. It can be safely removed to free up space as it is no longer used.
- If you use Docker, replace the `linkurious-enterprise-es` image with `linkurious-enterprise`. The `/elasticsearch` volume is obsolete: only the `/data` volume is needed.

## Hardened Docker image

In Linkurious Enterprise v4.4, the `linkurious-enterprise` Docker image is hardened: it is built on a minimal,
hardened Linux base image instead of Debian, and it ships only what Linkurious Enterprise needs to run.

**_Impacted clients:_**

- Clients running Linkurious Enterprise with Docker or Kubernetes.
- Clients running the container as `root` (the default before v4.4) and relying on it to fix the permissions
  of mounted folders.
- Clients running commands inside the container (`docker exec`, `kubectl exec`, custom health checks or probes),
  or building their own image on top of the Linkurious Enterprise image.

**_Benefits:_**

- Reduced attack surface: fewer packages, fewer vulnerabilities reported by image scanners.
- The container never runs as `root`.

**_Impacts:_**

The main changes compared to the previous image are:

| Area                         | Before v4.4                                                       | From v4.4                                                                |
| ---------------------------- | ----------------------------------------------------------------- | ------------------------------------------------------------------------ |
| Default user                 | Starts as `root`, then switches to `linkurious` (uid/gid `2013`)  | Starts directly as `linkurious` (uid/gid `2013`), or as the `--user` set |
| Mounted folder permissions   | Owner changed to `2013` automatically when started as `root`      | Never changed: the container stops at startup if they are not writable   |
| Tools available in the image | `bash`, `curl`, `jq`, `sqlite3`, `gosu`, `apt-get`                | Basic shell (`sh`) only, no package manager                              |
| Azure App Service storage    | `WEBSITES_ENABLE_APP_SERVICE_STORAGE=true` handled at startup     | Not handled anymore                                                      |

The user ID (`2013`), the exposed ports, the `/data` volume and the built-in health check (`/api/status`)
are unchanged.

**Folder permissions.** The `/data` folder (and its `config` and `server` sub-folders and configuration files)
must be writable by the user running the container. Otherwise, Linkurious Enterprise stops at startup with
a message such as `Path /data is not writable for user: 2013 or group: 2013`. To fix it, either:

- Change the owner of the mounted host folder: `chown -R 2013:2013 /path/to/my/data/folder`;
- Run the container as the owner of the host folder: `docker run --user "$(id -u):$(id -g)" ...`;
- On Kubernetes, set `fsGroup: 2013` in the pod `securityContext`.

Existing installations whose `/data` folder was already fixed by the previous image are usually not affected.
See [Bind mounts](https://doc.linkurious.com/admin-manual/latest/start/#bind-mounts).

**Tools in the image.** Scripts, health checks or probes that run `bash`, `curl`, `jq` or `sqlite3` inside
the container must be updated, for example to use `sh` or to run from outside the container.
Custom images built `FROM` the Linkurious Enterprise image can no longer install packages with `apt-get`.

**Non-hardened image.** If your deployment depends on the previous image, the non-hardened image is still
available from the same registry and with the same credentials, as
`linkurious/linkurious-enterprise-non-hardened:<version>`.
See [Non-hardened Docker image](https://doc.linkurious.com/admin-manual/latest/install/#non-hardened-docker-image).

## Older browsers no longer supported

In Linkurious Enterprise v4.4, support for browsers released more than 2 years ago has been removed.

**_Impacted clients:_**

- Clients whose users access Linkurious Enterprise with an older browser version than the ones listed below.

**_Benefits:_**

- Up-to-date security fixes from the browser vendors.

**_Impacts:_**

The following browser versions are now the oldest supported versions:

| Browser | Oldest supported version |
| ------- | ------------------------ |
| Chrome  | 131                      |
| Edge    | 131                      |
| Firefox | 133                      |

Older versions of these browsers are no longer guaranteed to work. Make sure that your users' browsers are up to date before updating Linkurious Enterprise.

## Copilot renamed to AI Agent

In Linkurious Enterprise v4.4, the "Copilot" feature has been renamed to "AI Agent", together with
its configuration keys, its API key right, its access right and its user preference.

**_Impacted clients:_**

- Clients using the REST API, scripts or deployment tools that read or write the AI Agent
  configuration, API key rights, group access rights or user preferences.

Clients who only use the user interface are not impacted.

**_Benefits:_**

- The feature has the same name everywhere, in the user interface, the documentation,
  the configuration and the REST API.
- The feature can no longer be confused with Microsoft Copilot.

**_Impacts:_**

The following names have changed:

| Area               | Before v4.4               | From v4.4                 |
| ------------------ | ------------------------- | ------------------------- |
| Configuration key  | `llm.copilotEnabled`      | `llm.aiAgentEnabled`      |
| Configuration key  | `llm.copilotAllowedTools` | `llm.aiAgentAllowedTools` |
| API key right      | `copilot.use`             | `aiAgent.use`             |
| Group access right | `useCopilot`              | `useAiAgent`              |
| User preference    | `copilot`                 | `aiAgent`                 |

The configuration file, the existing API keys, the group access rights and the user preferences
are migrated automatically on the first start of Linkurious Enterprise v4.4. No manual action is needed
for data stored in Linkurious Enterprise.

If you use scripts or deployment tools that send the old names, update them to use the new names.
For example:

- A script that enables the feature with `llm.copilotEnabled` through the configuration REST API.
- A script that creates API keys with the `copilot.use` right.
- A script that grants the `useCopilot` access right to a group.
