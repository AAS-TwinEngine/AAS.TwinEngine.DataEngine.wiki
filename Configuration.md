### Key configuration sections (DataEngine)

### PluginConfig

#### Plugins

Responsible for providing details of all available plugins that extend the Data Engine functionality. Plugins must implement and conform to the defined plugin contract (see [Plugin Documentation](https://github.com/AAS-TwinEngine/AAS.TwinEngine.DataEngine/wiki/Plugin)) to ensure compatibility and proper integration with the Data Engine.

| Key | Type | Example | Description |
| --- | --- | --- | --- |
| `Plugins` | array | `[{ ... }]` | List of available plugins. Plugins listed here can be discovered and called by the Data Engine. |

#### Plugin (Plugins[])

| Key | Type | Example | Description |
| --- | --- | --- | --- |
| `PluginName` | string | `"DPPplugin"` | Unique identifier for the plugin within the system. This name is used internally for plugin discovery, selection, and logging. Must be unique across all registered plugins. |
| `PluginUrl` | string | `"https://localhost:5058"` | Base URL endpoint of the plugin's API service. The Data Engine uses this URL to communicate with the plugin for operations like data retrieval. Must be a valid, accessible HTTP/HTTPS endpoint. |

### AasEnvironment

Defines the connection endpoints for AAS (Asset Administration Shell) repositories and registries. These settings tell the Data Engine where to find template data, registry information, and other AAS resources.

| Key | Type | Default | Example | Description |
| --- | -- | --- | -- | ---- |
| `DataEngineRepositoryBaseUrl` | string | - | `"https://localhost:5059"` | Base URL where the Data Engine API itself is hosted. This is the root address for all Data Engine operations. |
| `AasEnvironmentRepositoryBaseUrl` | string | - | `"http://localhost:8081"` | Base URL of the AAS environment repository (also known as the **Template Repository**). This service stores shell and submodel template data. The example value is from a BaSyx environment where it points to the `aas-environment` container. |
| `SubModelRepositoryPath` | string | `"submodels"` |- | Path added to the repository base URL to access submodels. Combined with `AasEnvironmentRepositoryBaseUrl` to form the full submodel endpoint. |
| `AasRegistryBaseUrl` | string | - | `"http://localhost:8082"` | Base URL of the AAS Registry service. This service manages shell descriptor templates and enables shell discovery. |
| `AasRegistryPath` | string | `"shell-descriptors"` | - | Path added to the registry base URL to access shell descriptors. Used with `AasRegistryBaseUrl` to query shell information. |
| `SubModelRegistryBaseUrl` | string | - | `"http://localhost:8083"` | Base URL of the Submodel Registry service. This service manages submodel descriptor data and submodel discovery. |
| `SubModelRegistryPath` | string | `"submodel-descriptors"` | - | Path added to `SubModelRegistryBaseUrl` to access submodel descriptors. |
| `AasRepositoryPath` | string | `"shells"` | - | Path added to the repository base URL to access AAS shells. |
| `SubmodelRefPath` | string | `"submodel-refs"` | - | Path added to access submodel references within a shell template. |
| `CustomerDomainUrl` | string | - | `"https://mm-software.com"` | Customer-specific domain URL used for submodel ID generation based on the AAS ID. This domain becomes part of generated identifiers. |


### TemplateMappingRules

Defines the mapping rules between incoming API request IDs and AAS template identifiers. This configuration enables the Data Engine to automatically select the appropriate template based on the requested ID, facilitating dynamic template resolution and routing.

#### SubmodelTemplateMappings

| Key | Type | Example | Description |
| --- | --- | ----- | ------ |
| `SubmodelTemplateMappings` | array | `[{ ... }]` | Array of submodel template mapping configurations. Each mapping establishes a relationship between route patterns and submodel template IDs, enabling the Data Engine to automatically resolve and apply the correct template during API requests. |

#### SubmodelTemplateMapping (SubmodelTemplateMappings[])

> **Note:** The `pattern` array supports **regex patterns** for flexible route matching, enabling powerful pattern-based template selection.

| Key | Type | Example | Description |
| --- | --- | --- | --- |
| `templateId` | string | `"https://admin-shell.io/idta/SubmodelTemplate/DigitalNameplate/3/0"` | Unique identifier (URI) of the submodel template conforming to AAS specification standards. This ID references the specific template structure. The template structure must be present in the template repository. |
| `pattern` | array | `["Nameplate", "DigitalNamePlate"]` | Array of route patterns (strings or regex) used to match incoming API request paths. When a requested ID matches any pattern in this array, the corresponding `templateId` is selected. |

#### ShellTemplateMappings

| Key | Type | Example | Description |
| --- | --- | --- | --- |
| `ShellTemplateMappings` | array | `[{ ... }]` | Array of AAS shell template mapping configurations. Defines how incoming requests are mapped to specific Asset Administration Shell templates, enabling template-based shell creation and management. |

#### ShellTemplateMapping (ShellTemplateMappings[])

| Key | Type | Example | Description |
| --- | --- | --- | --- |
| `templateId` | string | `"https://mm-software.com/aas/aasTemplate"` | Unique identifier (URI) of the AAS shell template. This ID references the shell structure definition, including supported submodels for that shell. This template provides the available submodel details for the requested ID. |
| `pattern` | array | `[""]` | Array of route patterns for matching incoming requests to this shell template. An empty string `""` typically represents the default/root template. Supports regex patterns for advanced matching scenarios. Multiple patterns can be defined to map different routes to the same shell template. |

#### AasIdExtractionRules

| Key | Type | Example | Description |
| --- | --- | --- | --- |
| `AasIdExtractionRules` | array | `[{ ... }]` | Array of rules defining how to extract AAS identifiers from the requested ID. These rules enable flexible ID extraction strategies to support different URL structures and naming conventions. |

#### AasIdExtractionRule (AasIdExtractionRules[])

| Key | Type | Example | Description |
| --- | --- | --- | --- |
| `Pattern` | string | `"Regex"` | Extraction strategy used to parse and extract the AAS ID. |
| `Index` | number | `6` | Zero-based index position used by the extraction strategy to locate the AAS ID. For example, when using `"Split"` pattern with separator `"/"`, an index of `6` extracts the 7th segment from the split result. The meaning varies based on the `Pattern` strategy employed. |
| `Separator` | string | `"/"` | Character or string used as a delimiter during extraction. For split-based strategies, this defines where to break the input string. Common values include `"/"` for URL paths, `":"` for namespaced IDs, or custom separators matching your identifier format. |

### MultiPluginConflictOption

Defines the conflict resolution strategy when multiple plugins provide data for the same semantic ID. This is critical in multi-plugin scenarios where semantic ID collisions can occur.

| Key | Type | Default | Description |
| --- | --- | --- | --- |
| `HandlingMode` | string | `"TakeFirst"` | Strategy for resolving conflicts when multiple plugins return data with identical semantic IDs. **`TakeFirst`**: Uses the data from the first plugin defined (order based on plugin registration sequence). **`SkipConflictingIds`**: Ignores all conflicting semantic IDs, only including IDs that have a single unique source. **`ThrowError`**: Raises an exception when conflicts are detected and marks the `/healthz` endpoint as unhealthy. Choose based on your system's tolerance for data duplication and error handling requirements. |

### AasxExportOptions

Configures the AASX (Asset Administration Shell Exchange) package export functionality, defining where and how AAS packages are generated and stored.

| Key | Type | Default | Description |
| --- | --- | --- | --- |
| `RootFolder` | string | `"aasx"` | Root directory path where AASX package files are exported using the `/serialization` endpoint. The Data Engine writes the main `.xml` file inside this folder while generating the `.aasx` file. |

### AasRegistryPreComputed

Controls the precomputation behavior for AAS Registry data. Enabling precomputation can significantly improve performance by avoiding real-time registry queries, especially useful for large-scale deployments with many shell descriptors.

| Key | Type | Default | Example | Description |
| --- | --- | --- | --- | --- |
| `IsPreComputed` | boolean | `false` | `true` | Determines whether the system should use precomputed registry data instead of querying the registry in real-time. When `true`, shell descriptors are fetched and cached according to the `ShellDescriptorCron` schedule, reducing registry load and improving response times. When `false`, all registry queries are performed on-demand. Enable for production environments with stable registry data. |
| `ShellDescriptorCron` | string | - | `"0 */3 * * * *"` | Cron expression defining the schedule for refreshing precomputed shell descriptor data. Only applies when `IsPreComputed` is `true`. Format: `second minute hour day month weekday` (6-field cron). Example: `"0 */3 * * * *"` runs every 3 minutes. Adjust frequency based on how often your registry data changes and acceptable data staleness. More frequent updates increase registry load but provide fresher data. |

### Semantics

Configures semantic ID generation and handling conventions used throughout the Data Engine. These settings ensure consistent semantic ID structures and enable proper handling of multi-language properties and internal indexing.

| Key | Type | Default | Description |
| --- | --- | --- | --- |
| `MultiLanguageSemanticPostfixSeparator` | string | `"_"` | Character or string used as a separator between the base semantic ID and language code postfix for multi-language properties. For example, with separator `"_"` and language `"en"`, a semantic ID like `"PropertyName"` becomes `"PropertyName_en"`. This enables language-specific property identification while maintaining a consistent naming pattern. |
| `SubmodelElementIndexContextPrefix` | string | `"_aastwinengineindex_"` | Prefix added to internally generated semantic IDs for indexed elements within SubmodelCollections and SubmodelLists. The prefix should be distinctive and understood by plugins. Example: if `contentInformation` has two collections, the Data Engine requests the second collection (index 2) using a semantic ID like `contentInformationSemanticId_aastwinengineindex_ 2`. |
| `InternalSemanticId` | string | `"InternalSemanticId"` | Special key identifier used to detect and flag internally generated semantic IDs within submodel templates. If an internal semantic ID is found in a submodel template, the Data Engine uses that semantic ID instead of generating a new one for the submodel element. |

### HttpRetryPolicyOptions

Adds a retry policy. If the Data Engine finds a service is not available, it retries the call before returning a response.

| Key | Type | Default | Description |
| --- | --- | --- | --- |
| `TemplateProvider:MaxRetryAttempts` | number | `3` | Maximum retry attempts when fetching templates. |
| `TemplateProvider:DelayInSeconds` | number | `10` | Delay in seconds between retries for templates. |
| `PluginDataProvider:MaxRetryAttempts` | number | `3` | Maximum retry attempts for plugin calls. |
| `PluginDataProvider:DelayInSeconds` | number | `10` | Delay in seconds between retries for plugin calls. |
| `SubmodelDescriptorProvider:MaxRetryAttempts` | number | `3` | Maximum retry attempts for registry descriptor calls. |
| `SubmodelDescriptorProvider:DelayInSeconds` | number | `10` | Delay in seconds between retries for registry descriptor calls. |

### OpenTelemetry

| Key | Type | Default | Description |
| --- | --- | --- | --- |
| `OtlpEndpoint` | string | `"http://localhost:4317"` | OTLP collector endpoint. |
| `ServiceName` | string | `"TwinEngine"` | Service name in traces/metrics/logs. |
| `ServiceVersion` | string | `"1.0.0"` | Service version label. |

### ApiConfiguration

| Key | Type | Default | Description |
| --- | --- | --- | --- |
| `BasePath` | string | `""` | Optional base path if the service is hosted behind a reverse proxy (e.g., `/api`). |

### Logging

| Key | Type | Default | Description |
| --- | --- | --- | --- |
| `LogLevel:Default` | string | `"Information"` | Default logging level for the application. |
| `LogLevel:Microsoft.AspNetCore` | string | `"Warning"` | Override for ASP.NET Core logs. |

### Serilog

| Key | Type | Default | Description |
| --- | --- | --- | --- |
| `Using` | array | `["Serilog.Sinks.Console","Serilog.Sinks.File"]` | Enabled sinks. |
| `MinimumLevel:Default` | string | `"Information"` | Default log level. |
| `MinimumLevel:Override` | object | `{ "Microsoft": "Warning", "System": "Error" }` | Namespace overrides. |
| `WriteTo` | array | `[...]` | Sink configurations. |
| `Enrich` | array | `["FromLogContext","WithThreadId"]` | Enrichers for log events. |
| `Properties` | object | `{ "Application": "DataEngine" }` | Static properties added to each log. |

### AllowedHosts

| Key | Type | Default | Description |
| --- | --- | --- | --- |
| `AllowedHosts` | string | `"*"` | Allowed host headers. Use `*` to allow all. |

## Configuration Overview

The DataEngine can be configured using two complementary approaches:

1. **Environment Variables** - Recommended for production deployments in containerized environments
2. **Configuration Files** - `appsettings.json` and environment-specific variants (`appsettings.development.json`, `appsettings.production.json`, etc.)

Both methods can be used together. Configuration sections are mapped using hierarchical naming conventions with `:` (colon) as the separator in environment variables.

### Configuration File Locations

- DataEngine: `AAS.TwinEngine.DataEngine/appsettings.json`
- Test Plugin: `AAS.TwinEngine.Plugin.TestPlugin/appsettings.json`

**Environment-Specific Files:**
- Local Development: Use `appsettings.development.json` to override settings for your local environment
- Production: Use `appsettings.production.json` and mount it into the container, or use environment variables

### Quick Start Example: Configuring Plugins

Below is an example of how to configure the same plugin using both methods.

#### Method 1: appsettings.json

```json
{
  "PluginConfig": {
    "Plugins": [
      {
        "PluginName": "DPPplugin",
        "PluginUrl": "https://localhost:5058"
      },
      {
        "PluginName": "SecondPlugin",
        "PluginUrl": "https://localhost:5059"
      }
    ]
  }
}
```

#### Method 2: Environment Variables

```bash
# First plugin
PluginConfig__Plugins__0__PluginName=DPPplugin
PluginConfig__Plugins__0__PluginUrl=https://localhost:5058

# Second plugin
PluginConfig__Plugins__1__PluginName=SecondPlugin
PluginConfig__Plugins__1__PluginUrl=https://localhost:5059
```

**Key mapping conventions for environment variables:**
- Hierarchical sections are separated by `__` (double underscore)
- Array indices are specified with `__0__`, `__1__`, etc.
- Colons in configuration keys are replaced with `__` (e.g., `LogLevel:Default` becomes `LogLevel__Default`)

---
## Typical Local Dev Flow

1. Start or configure dependent AAS services (or mock them if necessary).
2. Adjust `appsettings.development.json` to point to your local URLs for AAS services and plugins.
3. Run the Test Plugin (or your custom plugin) locally.
4. Run the main DataEngine API.
5. Use Swagger UI to explore and verify endpoints.
6. Run unit and module tests before pushing changes.