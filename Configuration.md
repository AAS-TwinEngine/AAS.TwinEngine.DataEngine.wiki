# DataEngine Configuration

---

## Configuration Versions at a Glance

The DataEngine supports two configuration schemas:

|                        | V2 (Current)                                                                                                | V1 (Legacy)                                                                                                              |
| ---------------------- | ----------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------ |
| **Status**             | **Recommended**                                                                                             | Deprecated - will be removed in v2.0.0                                                                                   |
| **Structure**          | Hierarchical, grouped by domain                                                                             | Flat, all sections at root level                                                                                         |
| **Top-level sections** | `General`, `Plugins`, `TemplateManagement`                                                                  | `PluginConfig`, `AasEnvironment`, `Semantics`, `HttpRetryPolicyOptions`, `TemplateMappingRules`, `HeaderForwarding`, ... |
| **Header mappings**    | Co-located with each service endpoint / plugin instance                                                     | Centralized under `HeaderForwarding`                                                                                     |
| **Retry policies**     | Per-domain (`Plugins:ResiliencePolicies`, `TemplateManagement:ResiliencePolicies`) with exponential backoff | Per-provider under `HttpRetryPolicyOptions` (fixed delay)                                                                |
| **Service endpoints**  | Separate endpoints for each template repository, registry                                                   | Single `AasEnvironmentRepositoryBaseUrl` for all                                                                         |

---

## Backward Compatibility

The DataEngine provides **full backward compatibility** for V1 configurations. You do **not** need to migrate immediately - existing V1 `appsettings.json` files continue to work without modification.

**How it works:**

1. On startup, the engine checks whether the configuration contains any V2 section (`General`, `Plugins:Instances`, or `TemplateManagement`).
2. If **none** of these sections exist, V1 mode is detected and built-in **legacy adapters** automatically translate V1 keys into V2 internal models.
3. If **any** V2 section exists, V2 mode is used and standard section binding applies.

> **Important:**
>
> - V1 configuration is deprecated and will be removed in a future major release (v2.0.0).
> - **Do not mix V1 and V2 sections** in the same configuration file. The system detects the version based on the presence of V2 sections - if any V2 section exists, all V1-only sections are ignored.
> - New deployments should use V2.

---

## V2 Configuration (Current - Recommended)

V2 organizes settings into four logical top-level groups plus a standalone conflict-resolution section:

| Section              | Purpose                                                                                                        |
| -------------------- | -------------------------------------------------------------------------------------------------------------- |
| `General`            | Cross-cutting concerns: logging, telemetry, allowed hosts, API base path, header sanitization, customer domain |
| `Plugins`            | Plugin instances, multi-language settings, retry policies, semantic indexing                                   |
| `TemplateManagement` | Template mapping rules, semantics, repository/registry endpoints, retry policies                               |

---

### General

Cross-cutting settings that apply globally to the DataEngine.

**Section path:** `General`

| Key                           | Type         | Default     | Description                                                                                                          |
| ----------------------------- | ------------ | ----------- | -------------------------------------------------------------------------------------------------------------------- |
| `CustomerDomainUrl`           | string (URI) | -           | Customer-specific domain URL used for submodel ID generation. This domain becomes part of generated identifiers.     |
| `DataEngineRepositoryBaseUrl` | string (URI) | -           | Base URL where the DataEngine API itself is hosted. Optional - only needed if the engine must reference its own URL. |
| `AllowedHosts`                | string       | `"*"`       | Semicolon-separated list of allowed host headers. Use `*` to allow all.                                              |
| `MaxFileAttachmentSizeBytes`  | number       | `104857600` | Maximum size in bytes for downloaded file attachments and thumbnails. The default is 100 MiB.                        |

#### General > Cache

Controls whether clients may request cache bypass for cached template and registry reads.

| Key                      | Type    | Default | Description                                                                                                  |
| ------------------------ | ------- | ------- | ------------------------------------------------------------------------------------------------------------ |
| `EnableNoCacheParameter` | boolean | `false` | Enables the `noCache=true` query parameter. When enabled, that parameter bypasses the cache for the request. |

If the feature is disabled, missing, or set to an invalid value, caching remains enabled. The development settings enable this option for local testing.

#### General > ApiConfiguration

| Key        | Type   | Default | Description                                                                          |
| ---------- | ------ | ------- | ------------------------------------------------------------------------------------ |
| `BasePath` | string | `""`    | Optional base path prefix if the service runs behind a reverse proxy (e.g., `/api`). |

#### General > HeaderSanitization

Configures header value validation before forwarding requests to downstream services.

| Key                              | Type           | Default                            | Description                                        |
| -------------------------------- | -------------- | ---------------------------------- | -------------------------------------------------- |
| `MaxHeaderSize`                  | number         | `8192`                             | Maximum allowed header value size in bytes.        |
| `MaxHeaderNameSize`              | number         | `256`                              | Maximum allowed header name size in bytes.         |
| `AllowedCharacters:HeaderNames`  | string (regex) | `"^[a-zA-Z0-9\\-_]+$"`             | Regex pattern for allowed header name characters.  |
| `AllowedCharacters:HeaderValues` | string (regex) | `"^[\\x20-\\x7E]+$"`               | Regex pattern for allowed header value characters. |
| `BlockedPatterns`                | array          | `["\\r\|\\n", "\\x00", "<script"]` | List of regex patterns to block in header values.  |

#### General > OpenTelemetry

| Key              | Type   | Default                   | Description                                            |
| ---------------- | ------ | ------------------------- | ------------------------------------------------------ |
| `OtlpEndpoint`   | string | `"http://localhost:4317"` | OTLP collector endpoint for traces, metrics, and logs. |
| `ServiceName`    | string | `"TwinEngine"`            | Service name reported in telemetry.                    |
| `ServiceVersion` | string | `"1.0.0"`                 | Service version label reported in telemetry.           |

#### General > Logging

> This section follows the standard ASP.NET Core logging configuration schema. For full details see the [Microsoft logging docs](https://learn.microsoft.com/en-us/aspnet/core/fundamentals/logging/).

For Example :
| Key | Type | Default | Description |
| --- | --- | --- | --- |
| `LogLevel:Default` | string | `"Information"` | Default logging level. |
| `LogLevel:Microsoft.AspNetCore` | string | `"Warning"` | Override for ASP.NET Core framework logs. |

#### General > Serilog

> This section follows the standard [Serilog configuration schema](https://github.com/serilog/serilog-settings-configuration). Any sink, enricher, or output template supported by Serilog can be configured here. Refer to the [Serilog documentation](https://serilog.net/) for the full list of options.

For Example :
| Key | Type | Default | Description |
| --- | --- | --- | --- |
| `Using` | array | `["Serilog.Sinks.Console", "Serilog.Sinks.File"]` | Enabled Serilog sinks. |
| `MinimumLevel:Default` | string | `"Information"` | Default Serilog log level. |
| `MinimumLevel:Override` | object | `{ "Microsoft": "Warning", "System": "Error" }` | Namespace-specific log level overrides. |
| `WriteTo` | array | `[...]` | Sink configurations (Console). |
| `Enrich` | array | `["FromLogContext", "WithThreadId"]` | Enrichers added to all log events. |
| `Properties` | object | `{ "Application": "DataEngine" }` | Static properties added to every log entry. |

---

### Plugins

Configures plugin instances, multi-language handling, semantic indexing, and resilience policies for plugin communication. Plugins must implement the defined plugin contract (see [Plugin Documentation](https://github.com/AAS-TwinEngine/AAS.TwinEngine.DataEngine/wiki/Plugin)).

**Section path:** `Plugins`

| Key                                 | Type   | Default                  | Description                                                                                                                            |
| ----------------------------------- | ------ | ------------------------ | -------------------------------------------------------------------------------------------------------------------------------------- |
| `SubmodelElementIndexContextPrefix` | string | `"_aastwinengineindex_"` | Prefix for internally generated semantic IDs for indexed elements in SubmodelCollections/SubmodelLists. Must be understood by plugins. |

#### Plugins > MultiLanguageProperty

| Key                        | Type   | Default | Description                                                                                |
| -------------------------- | ------ | ------- | ------------------------------------------------------------------------------------------ |
| `DefaultLanguages`         | array  | `[]`    | Language codes (e.g., `["de", "en"]`) to request by default for multi-language properties. |
| `SemanticPostfixSeparator` | string | `"_"`   | Separator between base semantic ID and language postfix (e.g., `PropertyName_en`).         |

#### Plugins > ResiliencePolicies > Retry

| Key                 | Type   | Default | Description                                                              |
| ------------------- | ------ | ------- | ------------------------------------------------------------------------ |
| `MaxRetryAttempts`  | number | `4`     | Maximum number of retry attempts when calling a plugin.                  |
| `DelayInSeconds`    | number | `7`     | Base delay in seconds between retries.                                   |
| `BackoffMultiplier` | double | `2.0`   | Multiplier applied to the delay for exponential backoff between retries. |
| `TimeoutInSeconds`  | number | `30`    | Maximum duration in seconds allowed for each plugin request.             |

#### Plugins > Instances[]

Each element defines a registered plugin instance. The `Name` must be unique across all plugins.

| Key              | Type         | Default | Description                                                                                    |
| ---------------- | ------------ | ------- | ---------------------------------------------------------------------------------------------- |
| `Name`           | string       | -       | Unique identifier for the plugin. Used for discovery, selection, and logging.                  |
| `baseUrl`        | string (URI) | -       | Base URL of the plugin's API service.                                                          |
| `healthEndpoint` | string       | `""`    | Health-check path. Defaults to `/healthz` for plugins when omitted.                            |
| `headerMappings` | array        | `[]`    | Header forwarding rules for this plugin (see [HeaderMappings](#header-mappings-object) below). |

##### Header Mappings Object

Each entry in a `headerMappings` array defines how an incoming request header is forwarded to the downstream service.

| Key        | Type    | Default | Description                                                                         |
| ---------- | ------- | ------- | ----------------------------------------------------------------------------------- |
| `source`   | string  | -       | Name of the incoming request header to read.                                        |
| `target`   | string  | -       | Name of the outgoing header to write on the forwarded request.                      |
| `required` | boolean | `false` | If `true`, the request fails when this header is missing from the incoming request. |

---

### TemplateManagement

Manages template mapping, semantic configuration, and connections to AAS template repositories and registries.

**Section path:** `TemplateManagement`

#### TemplateManagement > ResiliencePolicies > Retry

| Key                 | Type   | Default | Description                                                                |
| ------------------- | ------ | ------- | -------------------------------------------------------------------------- |
| `MaxRetryAttempts`  | number | `4`     | Maximum retry attempts for template/registry calls.                        |
| `DelayInSeconds`    | number | `7`     | Base delay in seconds between retries.                                     |
| `BackoffMultiplier` | double | `2.0`   | Multiplier for exponential backoff.                                        |
| `TimeoutInSeconds`  | number | `30`    | Maximum duration in seconds allowed for each template or registry request. |

#### TemplateManagement > SubmodelBatchProcessing

Controls batching of submodel value requests when a single configured plugin advertises `hasSubmodelBatch: true`. Requests are grouped by compatible schema and sent to the plugin through `POST /data`.

| Key                   | Type   | Default | Example appsettings value | Description                                                 |
| --------------------- | ------ | ------- | ------------------------- | ----------------------------------------------------------- |
| `BatchSize`           | number | `50`    | `250`                     | Maximum number of submodel requests grouped into one batch. |
| `BatchMaxConcurrency` | number | `4`     | `10`                      | Maximum number of batch requests processed concurrently.    |

#### TemplateManagement > TemplateMappingRules

Defines the mapping rules between incoming API request IDs and AAS template identifiers. The DataEngine uses these rules to automatically select the correct template.

##### SubmodelTemplateMappings[]

> **Note:** The `pattern` array supports **regex patterns** for flexible route matching.

| Key          | Type   | Example                                                               | Description                                                                                                             |
| ------------ | ------ | --------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------- |
| `templateId` | string | `"https://admin-shell.io/idta/SubmodelTemplate/DigitalNameplate/3/0"` | URI of the submodel template (must exist in the template repository and template registry).                             |
| `pattern`    | array  | `["Nameplate", "DigitalNamePlate"]`                                   | Route patterns (strings or regex). When a requested ID matches any pattern, the corresponding `templateId` is selected. |

##### ShellTemplateMappings[]

| Key          | Type   | Example                                     | Description                                                                                     |
| ------------ | ------ | ------------------------------------------- | ----------------------------------------------------------------------------------------------- |
| `templateId` | string | `"https://mm-software.com/aas/aasTemplate"` | URI of the AAS shell and shell descriptors template.                                            |
| `pattern`    | array  | `[""]`                                      | Route patterns for shell template selection. Empty string `""` represents the default template. |

##### AasIdExtractionRules[]

Defines how to extract the Asset Reference (product ID) from the incoming `shellIdentifier`.
The DataEngine evaluates rules **in order** — the first rule that successfully extracts and validates a value wins.

Two extraction strategies are supported:

- **Regex** — Applies a regex pattern with capture groups. `Index` specifies which capture group to extract (1-based).
- **Split** — Splits the identifier by a separator character. `Index` specifies the segment to pick (1-based). Optionally, `EndIndex` can specify a range of segments to join back together.

When multiple rules are configured, each rule **must** include a `ValidationPattern` — a regex that validates the extracted value. If validation fails, the engine skips to the next rule. This enables ordered fallback from more specific patterns to more general ones.

A single rule does not require `ValidationPattern`.

| Property            | Type    | Required    | Description                                                                                                                             |
| ------------------- | ------- | ----------- | --------------------------------------------------------------------------------------------------------------------------------------- |
| `Strategy`          | enum    | Yes         | `Regex` or `Split`.                                                                                                                     |
| `Pattern`           | string  | Yes         | Regex pattern (for `Regex` strategy) or separator character (for `Split` strategy).                                                     |
| `Index`             | int     | Yes         | Capture group number (for `Regex`, 1-based) or segment index (for `Split`, 1-based).                                                    |
| `EndIndex`          | int?    | No          | End segment index for `Split` range extraction (1-based, inclusive). Segments from `Index` to `EndIndex` are joined with the separator. |
| `ValidationPattern` | string? | Conditional | Regex to validate the extracted value. **Required when multiple rules are configured.**                                                 |

**Example: Multi-rule fallback**

```json
"AasIdExtractionRules": [
  {
    "Strategy": "Regex",
    "Pattern": "^https?://[^/]+/ids/(?:aas|submodel)/([0-9]+-[0-9]+/[0-9]+-[0-9]+/v[0-9]+)(?:/|$)",
    "Index": 1,
    "ValidationPattern": "^[0-9-]+/[0-9-]+/v[0-9]+$"
  },
  {
    "Strategy": "Regex",
    "Pattern": "^https?://[^/]+/ids/(?:aas|submodel)/([0-9]+-[0-9]+/[0-9]+-[0-9]+)(?:/|$)",
    "Index": 1,
    "ValidationPattern": "^[0-9-]+/[0-9-]+$"
  },
  {
    "Strategy": "Regex",
    "Pattern": "^https?://[^/]+/ids/(?:aas|submodel)/([0-9]+-[0-9]+)(?:/|$)",
    "Index": 1,
    "ValidationPattern": "^[0-9-]+$"
  },
  {
    "Strategy": "Split", //Range Split
    "Pattern": "/",
    "Index": 4,
    "EndIndex": 5,
    "ValidationPattern": "^[0-9\\-/]+$"
  }
]
```

**Example: Single rule (no ValidationPattern needed)**

```json
"AasIdExtractionRules": [
  {
    "Strategy": "Split", //index Split
    "Pattern": "/",
    "Index": 5
  }
]
```

#### TemplateManagement > Semantics

| Key                  | Type   | Default                | Description                                                                                                                                          |
| -------------------- | ------ | ---------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------- |
| `InternalSemanticId` | string | `"InternalSemanticId"` | Key used to detect internally generated semantic IDs in submodel templates. When found, the DataEngine uses that ID instead of generating a new one. |

#### TemplateManagement > Service Endpoints

V2 defines **separate endpoints** for each template repository and registry, each with its own base URL and header mappings. This enables independent authentication and routing per service.

**Available endpoints:**

| Key                                    | Purpose                                                   |
| -------------------------------------- | --------------------------------------------------------- |
| `AasTemplateRepository`                | AAS template repository (stores AAS shell templates)      |
| `SubmodelTemplateRepository`           | Submodel template repository (stores submodel templates)  |
| `ConceptDescriptionTemplateRepository` | Concept description template repository                   |
| `AasTemplateRegistry`                  | AAS Registry service (shell descriptor discovery)         |
| `SubmodelTemplateRegistry`             | Submodel Registry service (submodel descriptor discovery) |

Each endpoint object has the same structure:

| Key                             | Type         | Default | Description                                                                                     |
| ------------------------------- | ------------ | ------- | ----------------------------------------------------------------------------------------------- |
| `Name`                          | string       | -       | Logical name of the service (used for HttpClient registration).                                 |
| `baseUrl`                       | string (URI) | -       | Base URL of the service.                                                                        |
| `healthEndpoint`                | string       | `""`    | Health-check path. Defaults to `/actuator/health` for template repositories and registries.     |
| `headerMappings`                | array        | `[]`    | Header forwarding rules (same schema as [HeaderMappings](#header-mappings-object)).             |
| `ConcurrentOperationsLimit`     | number       | `100`   | Maximum concurrent operations for the service client. The branch appsettings set this to `250`. |
| `LocalCacheExpirationInMinutes` | number       | `5`     | Local cache expiration for template and registry GET responses, in minutes.                     |

---

### MultiPluginConflictOption

Defines the conflict resolution strategy when multiple plugins return data for the same semantic ID.

**Section path:** `MultiPluginConflictOption`

| Key            | Type   | Default       | Description                                                                                                                                                                                                           |
| -------------- | ------ | ------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `HandlingMode` | string | `"TakeFirst"` | **`TakeFirst`** - use data from the first registered plugin. **`SkipConflictingIds`** - ignore all conflicting IDs, keep only unique sources. **`ThrowError`** - raise an exception and mark `/healthz` as unhealthy. |

---

## V1 Configuration (Legacy - Deprecated)

> **Deprecation Notice:** V1 configuration is deprecated and will be removed in v2.0.0. Use [V2 Configuration](#v2-configuration-current--recommended) for new deployments. Existing V1 configurations continue to work via automatic migration adapters.

V1 uses flat, top-level sections with no hierarchical grouping. All settings sit at the root of `appsettings.json`.

### V1 Section Reference

<details>
<summary><strong>PluginConfig</strong> - Plugin definitions</summary>

| Key                    | Type         | Description               |
| ---------------------- | ------------ | ------------------------- |
| `Plugins[].PluginName` | string       | Unique plugin identifier. |
| `Plugins[].PluginUrl`  | string (URI) | Plugin API endpoint.      |

</details>

<details>
<summary><strong>AasEnvironment</strong> - AAS repository & registry URLs</summary>

| Key                               | Type         | Description                        |
| --------------------------------- | ------------ | ---------------------------------- |
| `DataEngineRepositoryBaseUrl`     | string (URI) | DataEngine's own base URL.         |
| `AasEnvironmentRepositoryBaseUrl` | string (URI) | Template repository URL.           |
| `AasRegistryBaseUrl`              | string (URI) | AAS Registry URL.                  |
| `SubModelRegistryBaseUrl`         | string (URI) | Submodel Registry URL.             |
| `CustomerDomainUrl`               | string (URI) | Customer domain for ID generation. |

</details>

<details>
<summary><strong>TemplateMappingRules</strong> - Template matching rules</summary>

`SubmodelTemplateMappings` and `ShellTemplateMappings` share the same structure as V2 `TemplateManagement:TemplateMappingRules`. See [TemplateMappingRules](#templatemanagement--templatemappingrules).

`AasIdExtractionRules` uses a different schema in V1:

| Key         | Type   | Description                                                    |
| ----------- | ------ | -------------------------------------------------------------- |
| `Pattern`   | string | Strategy name (e.g., `"Split"`). In V2 this became `Strategy`. |
| `Index`     | number | 0-based index. In V2 this is **1-based**.                      |
| `Separator` | string | Delimiter character. In V2 this became `Pattern`.              |

See [AasIdExtractionRules migration](#key-renames-and-restructuring) for full mapping.

</details>

<details>
<summary><strong>Semantics</strong> - Semantic ID settings</summary>

| Key                                     | Type   | Default                  | Description                                   |
| --------------------------------------- | ------ | ------------------------ | --------------------------------------------- |
| `MultiLanguageSemanticPostfixSeparator` | string | `"_"`                    | Separator for language-specific semantic IDs. |
| `SubmodelElementIndexContextPrefix`     | string | `"_aastwinengineindex_"` | Prefix for indexed element semantic IDs.      |
| `InternalSemanticId`                    | string | `"InternalSemanticId"`   | Key for detecting internal semantic IDs.      |

</details>

<details>
<summary><strong>HttpRetryPolicyOptions</strong> - Retry policies (per provider)</summary>

| Key                                           | Type   | Default | Description                     |
| --------------------------------------------- | ------ | ------- | ------------------------------- |
| `TemplateProvider:MaxRetryAttempts`           | number | `3`     | Max retries for template calls. |
| `TemplateProvider:DelayInSeconds`             | number | `10`    | Delay between template retries. |
| `PluginDataProvider:MaxRetryAttempts`         | number | `3`     | Max retries for plugin calls.   |
| `PluginDataProvider:DelayInSeconds`           | number | `10`    | Delay between plugin retries.   |
| `SubmodelDescriptorProvider:MaxRetryAttempts` | number | `3`     | Max retries for registry calls. |
| `SubmodelDescriptorProvider:DelayInSeconds`   | number | `10`    | Delay between registry retries. |

</details>

<details>
<summary><strong>HeaderForwarding</strong> - Header sanitization & mapping</summary>

| Key                                   | Type   | Description                                                   |
| ------------------------------------- | ------ | ------------------------------------------------------------- |
| `HeaderSanitization`                  | object | Sanitization rules (same as V2 `General:HeaderSanitization`). |
| `HeaderMappings:TemplateRepository`   | array  | Header rules for the template repository.                     |
| `HeaderMappings:TemplateRegistry`     | array  | Header rules for the template registry.                       |
| `HeaderMappings:Plugins:{PluginName}` | array  | Header rules per plugin (keyed by `PluginName`).              |

</details>

---

## V1 to V2 Migration Guide

### Migration Mapping Table

| V1 Section / Key                                        | V2 Section / Key                                                | Notes                                                         |
| ------------------------------------------------------- | --------------------------------------------------------------- | ------------------------------------------------------------- |
| `ApiConfiguration`                                      | `General:ApiConfiguration`                                      | Moved under `General`.                                        |
| `AasEnvironment:CustomerDomainUrl`                      | `General:CustomerDomainUrl`                                     | Moved under `General`.                                        |
| `AasEnvironment:DataEngineRepositoryBaseUrl`            | `General:DataEngineRepositoryBaseUrl`                           | Moved under `General`.                                        |
| `AasEnvironment:AasEnvironmentRepositoryBaseUrl`        | `TemplateManagement:AasTemplateRepository:baseUrl`              | Applied to all 3 repository endpoints.                        |
| `AasEnvironment:AasRegistryBaseUrl`                     | `TemplateManagement:AasTemplateRegistry:baseUrl`                | Now a named service endpoint.                                 |
| `AasEnvironment:SubModelRegistryBaseUrl`                | `TemplateManagement:SubmodelTemplateRegistry:baseUrl`           | Now a named service endpoint.                                 |
| `PluginConfig:Plugins[].PluginName`                     | `Plugins:Instances[].Name`                                      | Property renamed.                                             |
| `PluginConfig:Plugins[].PluginUrl`                      | `Plugins:Instances[].baseUrl`                                   | Property renamed.                                             |
| `HeaderForwarding:HeaderMappings:Plugins:{name}`        | `Plugins:Instances[].headerMappings`                            | Co-located with each plugin instance.                         |
| `HeaderForwarding:HeaderMappings:TemplateRepository`    | `TemplateManagement:AasTemplateRepository:headerMappings`       | Applied to all 3 repository endpoints.                        |
| `HeaderForwarding:HeaderMappings:TemplateRegistry`      | `TemplateManagement:AasTemplateRegistry:headerMappings`         | Co-located with the endpoint.                                 |
| `HeaderForwarding:HeaderSanitization`                   | `General:HeaderSanitization`                                    | Moved under `General`.                                        |
| `Semantics:MultiLanguageSemanticPostfixSeparator`       | `Plugins:MultiLanguageProperty:SemanticPostfixSeparator`        | Moved to plugins section.                                     |
| `Semantics:SubmodelElementIndexContextPrefix`           | `Plugins:SubmodelElementIndexContextPrefix`                     | Moved to plugins section.                                     |
| `Semantics:InternalSemanticId`                          | `TemplateManagement:Semantics:InternalSemanticId`               | Moved to template management.                                 |
| `MultiLanguageProperty:DefaultLanguages`                | `Plugins:MultiLanguageProperty:DefaultLanguages`                | Moved to plugins section.                                     |
| `TemplateMappingRules`                                  | `TemplateManagement:TemplateMappingRules`                       | Moved under `TemplateManagement`.                             |
| `TemplateMappingRules:AasIdExtractionRules[].Pattern`   | `TemplateMappingRules:AasIdExtractionRules[].Strategy`          | Renamed; was strategy name, now an enum (`Regex` \| `Split`). |
| `TemplateMappingRules:AasIdExtractionRules[].Separator` | `TemplateMappingRules:AasIdExtractionRules[].Pattern`           | Renamed; now holds the regex or separator.                    |
| `TemplateMappingRules:AasIdExtractionRules[].Index`     | `TemplateMappingRules:AasIdExtractionRules[].Index`             | Changed from 0-based to **1-based**.                          |
| —                                                       | `TemplateMappingRules:AasIdExtractionRules[].EndIndex`          | **New.** End segment index for Split range extraction.        |
| —                                                       | `TemplateMappingRules:AasIdExtractionRules[].ValidationPattern` | **New.** Required when multiple rules are configured.         |

| `HttpRetryPolicyOptions:PluginDataProvider` | `Plugins:ResiliencePolicies:Retry` | Unified retry config with backoff multiplier. |
| `HttpRetryPolicyOptions:TemplateProvider` | `TemplateManagement:ResiliencePolicies:Retry` | Unified retry config with backoff multiplier. |
| `AllowedHosts` | `General:AllowedHosts` | Moved under `General`. |
| `OpenTelemetry` | `General:OpenTelemetry` | Moved under `General`. |
| `Serilog` | `General:Serilog` | Moved under `General`. |

### Key Renames and Restructuring

**Plugin instances** - property names changed:

```
V1: PluginConfig.Plugins[].PluginName  →  V2: Plugins.Instances[].Name
V1: PluginConfig.Plugins[].PluginUrl   →  V2: Plugins.Instances[].baseUrl
```

**Retry policies** - now include exponential backoff:

```
V1: HttpRetryPolicyOptions.TemplateProvider.MaxRetryAttempts  →  V2: TemplateManagement.ResiliencePolicies.Retry.MaxRetryAttempts
V1: HttpRetryPolicyOptions.TemplateProvider.DelayInSeconds    →  V2: TemplateManagement.ResiliencePolicies.Retry.DelayInSeconds
                                                                  V2: TemplateManagement.ResiliencePolicies.Retry.BackoffMultiplier (new)
```

**Header mappings** - moved from centralized `HeaderForwarding` to each service endpoint:

```
V1: HeaderForwarding.HeaderMappings.TemplateRepository[].Source  →  V2: TemplateManagement.AasTemplateRepository.headerMappings[].source
V1: HeaderForwarding.HeaderMappings.Plugins.{name}[].Source      →  V2: Plugins.Instances[{index}].headerMappings[].source
```

**AasIdExtractionRules** - restructured with strategy-based extraction:

```
V1: AasIdExtractionRules[].Pattern (was strategy name)  →  V2: AasIdExtractionRules[].Strategy (enum: Regex | Split)
V1: AasIdExtractionRules[].Separator                    →  V2: AasIdExtractionRules[].Pattern (regex or separator)
V1: AasIdExtractionRules[].Index (0-based)              →  V2: AasIdExtractionRules[].Index (1-based)
                                                            V2: AasIdExtractionRules[].EndIndex (new, for Split ranges)
                                                            V2: AasIdExtractionRules[].ValidationPattern (new, for multi-rule fallback)
```

---

## Configuration Methods

### Method 1: Configuration File (appsettings.json)

```json
{
  "Plugins": {
    "Instances": [
      {
        "Name": "DPPplugin",
        "baseUrl": "https://localhost:5058",
        "headerMappings": []
      },
      {
        "Name": "SecondPlugin",
        "baseUrl": "https://localhost:5059",
        "headerMappings": []
      }
    ]
  }
}
```

### Method 2: Environment Variables

```bash
# First plugin
Plugins__Instances__0__Name=DPPplugin
Plugins__Instances__0__baseUrl=https://localhost:5058

# Second plugin
Plugins__Instances__1__Name=SecondPlugin
Plugins__Instances__1__baseUrl=https://localhost:5059
```

**Mapping conventions for environment variables:**

- Hierarchical sections are separated by `__` (double underscore)
- Array indices are specified with `__0__`, `__1__`, etc.
- Colons in configuration keys are replaced with `__`

---

## Typical Local Dev Flow

1. Start or configure dependent AAS services (or mock them if necessary).
2. Adjust `appsettings.development.json` to point to your local URLs for AAS services and plugins.
3. Run the Test Plugin (or your custom plugin) locally.
4. Run the main DataEngine API.
5. Use Swagger UI to explore and verify endpoints.
6. Run unit and module tests before pushing changes.
