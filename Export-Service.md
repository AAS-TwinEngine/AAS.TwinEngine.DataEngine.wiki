# Export Service

The Export Service periodically copies selected Asset Administration Shell (AAS) data from a source API to a target AAS repository or registry. This makes selected data available in another environment without changing the source.

It is a scheduled, one-way export, not a live proxy or a two-way synchronization service. The source is the authority for exported data; the target can also contain data managed independently by its own users or applications.

Identifiers are not changed during export: exported shells, submodels, descriptors, and concept descriptions keep the same IDs in the target as in the source. This works only if the source repository is not publicly available and the AAS there is not accessible. Otherwise, the same IDs would resolve to the same AAS in both the source and the target environment.

## Architecture

The plugin supplies data to DataEngine. The Export Service reads AAS entities through the configured source API, then applies the required changes to the target. It does not call the plugin directly. DataEngine is one possible source; another compatible AAS API can be configured instead.

```mermaid
flowchart LR
	Schedule["Configured schedule"] --> Export["Export Service"]
	Plugin["DataEngine plugin"] <-->|"Data and metadata requests"| DataEngine["DataEngine"]
	DataEngine <-->|"Paged reads and GET by ID"| Export
	Export -->|"POST: create"| Target["External AAS repository / registry"]
	Export -->|"PUT: update"| Target
	Export -->|"DELETE: remove managed copy"| Target
	Export <-->|"Read and update ownership records"| StateStore[("PostgreSQL state store")]
```

The arrows show the service relationships and operations. The Export Service reads from the source; it does not modify DataEngine or plugin data. It writes to the target and stores ownership metadata in PostgreSQL.

## What Gets Exported

Each entity type can be enabled or disabled independently. The service supports:

- Asset Administration Shells (shells)
- Submodels
- Shell and submodel descriptors
- Concept descriptions

The Export Service processes concept descriptions and submodels before their descriptors and shells, then performs deletion checks in reverse order. This helps preserve references while related entities are exported or removed.

## Create, Update, and Delete

On each run, the service reads the enabled entities from the source and compares their identifiers and content hashes with its PostgreSQL ownership records. The state store records which entities the Export Service manages and the last source hash it processed; it does not store AAS payloads.

| Condition | Target operation | Ownership state |
|---|---|---|
| Entity is in the source but not in the Export Service's state store | Create with `POST` | Record the identifier and source hash after the target accepts the write |
| Entity is in both places and the source content has changed | Update with `PUT` | Refresh the recorded source hash after the target accepts the write |
| Entity is in both places and the source content is unchanged | Skip | No change; the target is not read |
| Entity is in the state store but missing from the source listing | Verify with a source `GET` by ID; if the source returns `404`, delete it from the target | Remove the ownership record after deletion |

An entity is deleted from the target only when the source confirms it no longer exists (`404`). In all other cases the target copy and its ownership record are kept:

- The source still returns the entity, so it was only missing from the listing.
- The source cannot be reached or returns an error, so the check is inconclusive.

The check is repeated on the next run.

The target is not scanned to discover changes made outside the Export Service. As a result, a target entity that is manually changed or removed may not be repaired when the source hash is unchanged. The state store is an ownership ledger, not a backup of the target or proof that the target still matches the source.

When a create conflicts with an existing target identifier that the Export Service does not manage, the service does not overwrite that entity. Resolve the identifier conflict in the target before retrying. A limited exception applies when a registry automatically creates a shell or submodel descriptor for an entity the Export Service already manages; that descriptor can be reconciled with the source.

## Adding Configuration

An administrator adds the `ExportService` settings to the service's deployment configuration. Depending on the hosting environment, settings may be supplied in a settings file, container environment variables, or a secrets manager. No change to the AAS data itself is needed.

The example below shows the main settings for a scheduled export. The example addresses are placeholders; replace them with addresses reachable from the Export Service. Source and target may be hosted separately.

```json
{
	"ExportService": {
		"Scheduler": {
			"Enabled": true,
			"CronExpression": "0 * * * *",
			"RunTimeoutMinutes": 30
		},
		"Resilience": {
			"MaxRetryAttempts": 3,
			"InitialDelaySeconds": 2,
			"BackoffMultiplier": 2.0,
			"TimeoutInSeconds": 30
		},
		"Performance": {
			"MaxDegreeOfParallelism": 8
		},
		"StateStore": {
			"ConnectionString": "Host=<database-host>;Port=5432;Database=<database-name>;Username=<username>;Password=<password>",
			"Schema": "export_service"
		},
		"Sources": {
			"ShellDescriptors": {
				"BaseUrl": "https://source.example.com",
				"Path": "/shell-descriptors",
				"HealthEndpoint": "/healthz",
				"Limit": 250,
				"Enabled": true,
				"Auth": { "Kind": "None" }
			},
			"SubmodelDescriptors": {
				"BaseUrl": "https://source.example.com",
				"Path": "/submodel-descriptors",
				"HealthEndpoint": "/healthz",
				"Limit": 250,
				"Enabled": true,
				"Auth": { "Kind": "None" }
			},
			"Shells": {
				"BaseUrl": "https://source.example.com",
				"Path": "/shells",
				"HealthEndpoint": "/healthz",
				"Limit": 250,
				"Enabled": true,
				"Auth": { "Kind": "None" }
			},
			"Submodels": {
				"BaseUrl": "https://source.example.com",
				"Path": "/submodels",
				"HealthEndpoint": "/healthz",
				"Limit": 250,
				"Enabled": true,
				"Auth": { "Kind": "None" }
			},
			"ConceptDescriptions": {
				"BaseUrl": "https://source-registry.example.com",
				"Path": "/concept-descriptions",
				"HealthEndpoint": "/health",
				"Limit": 250,
				"Enabled": true,
				"Auth": { "Kind": "None" }
			}
		},
		"Targets": {
			"ShellDescriptors": {
				"BaseUrl": "https://target.example.com",
				"Path": "/shell-descriptors",
				"HealthEndpoint": "/health",
				"Auth": { "Kind": "None" }
			},
			"SubmodelDescriptors": {
				"BaseUrl": "https://target.example.com",
				"Path": "/submodel-descriptors",
				"HealthEndpoint": "/health",
				"Auth": { "Kind": "None" }
			},
			"Shells": {
				"BaseUrl": "https://target.example.com",
				"Path": "/shells",
				"HealthEndpoint": "/health",
				"Auth": { "Kind": "None" }
			},
			"Submodels": {
				"BaseUrl": "https://target.example.com",
				"Path": "/submodels",
				"HealthEndpoint": "/health",
				"Auth": { "Kind": "None" }
			},
			"ConceptDescriptions": {
				"BaseUrl": "https://target.example.com",
				"Path": "/concept-descriptions",
				"HealthEndpoint": "/health",
				"Auth": { "Kind": "None" }
			}
		}
	}
}
```

### What the Settings Mean

| Setting | Purpose |
|---|---|
| `Scheduler.Enabled` | Turns scheduled runs on or off. |
| `Scheduler.CronExpression` | Sets the run schedule. The example runs at the start of every hour; schedules are interpreted in UTC. |
| `Scheduler.RunTimeoutMinutes` | Maximum time allowed for one run. |
| `Sources` and `Targets` | List the information to read from the source and the matching destination paths in the target. The names are `ShellDescriptors`, `SubmodelDescriptors`, `Shells`, `Submodels`, and `ConceptDescriptions`. |
| `BaseUrl` | The service address used to reach that source or target. Use an address reachable from the Export Service, not necessarily the address a browser uses. |
| `Path` | The collection path for that kind of AAS information. |
| `HealthEndpoint` | The relative health-check path supported by that service. DataEngine commonly uses `/healthz`; BaSyx services commonly use `/health`. Confirm the route for your deployment. |
| `Sources.<Kind>.Enabled` | Selects whether that kind is exported. Set this only under `Sources`; it controls reading and the matching target writes. There is no separate target enable switch. |
| `Sources.<Kind>.Limit` | Maximum number of source records requested in one page. The default is 250. |
| `Auth` | Describes how the service authenticates to that endpoint. Use `None` only when the endpoint does not require authentication. |
| `Resilience` | Controls retries and the time allowed for an outgoing request. |
| `Performance.MaxDegreeOfParallelism` | Limits how many target operations can run at once. Start conservatively and increase only after checking target capacity. |
| `StateStore` | Identifies the PostgreSQL database used to remember which target records the Export Service manages. This storage must persist between runs. |

For example, to export shells but not descriptors, keep `Sources.Shells.Enabled` set to `true` and set `Enabled` to `false` for `Sources.ShellDescriptors`. The matching target settings still describe where enabled data is written; they do not turn a source type on by themselves.


### Authentication and Secrets

When an endpoint requires authentication, configure its `Auth` settings. The supported choices are:

- `None` when no credentials are required.
- `StaticBearer` when the service has a pre-issued access token.
- `OAuth2ClientCredentials` when the service obtains a token using a client ID and client secret. A token endpoint and optional scope can also be supplied.

`Auth` is set separately for each entry under `Sources` and `Targets`, so every endpoint can use a different method.

| Setting | Required for | Purpose |
|---|---|---|
| `Auth.Kind` | All | `None`, `StaticBearer`, or `OAuth2ClientCredentials`. |
| `Auth.BearerToken` | `StaticBearer` | The pre-issued token, sent as `Authorization: Bearer <token>`. The service does not renew it; replace it before it expires. |
| `Auth.TokenEndpoint` | `OAuth2ClientCredentials` | URL of the OAuth 2.0 token endpoint. |
| `Auth.ClientId` | `OAuth2ClientCredentials` | Client ID registered with the identity provider. |
| `Auth.ClientSecret` | `OAuth2ClientCredentials` | Client secret for that client. |
| `Auth.Scope` | Optional | Scope requested with the token. Omit it if the identity provider does not need one. |

With `OAuth2ClientCredentials`, the service requests a token with the `client_credentials` grant and reuses it until it expires. If a required value is missing, the call to that endpoint fails with an authentication error.

Static bearer token for a target:

```json
"Targets": {
	"Shells": {
		"BaseUrl": "https://target.example.com",
		"Path": "/shells",
		"HealthEndpoint": "/health",
		"Auth": {
			"Kind": "StaticBearer",
			"BearerToken": "<access-token>"
		}
	}
}
```

OAuth 2.0 client credentials for a source:

```json
"Sources": {
	"Shells": {
		"BaseUrl": "https://source.example.com",
		"Path": "/shells",
		"HealthEndpoint": "/healthz",
		"Limit": 250,
		"Enabled": true,
		"Auth": {
			"Kind": "OAuth2ClientCredentials",
			"TokenEndpoint": "https://auth.example.com/connect/token",
			"ClientId": "<client-id>",
			"ClientSecret": "<client-secret>",
			"Scope": "<scope>"
		}
	}
}
```

Provide tokens and client secrets through your deployment's secret-management feature or protected environment variables. Do not commit real credentials to a source repository or include them in a shared example. As environment variables, nested settings use a double underscore as separator:

```yaml
- ExportService__Targets__Shells__Auth__Kind=OAuth2ClientCredentials
- ExportService__Targets__Shells__Auth__TokenEndpoint=https://auth.example.com/connect/token
- ExportService__Targets__Shells__Auth__ClientId=<client-id>
- ExportService__Targets__Shells__Auth__ClientSecret=<client-secret>
- ExportService__Targets__Shells__Auth__Scope=<scope>
```

### Configuration Checklist

1. Confirm the source and target addresses, collection paths, and health-check routes with their administrators.
2. Enable only the source kinds that should be synchronized, and include the related kinds needed by the target consumers.
3. Confirm read permission at the source and write permission at the target.
4. Configure persistent PostgreSQL ownership storage and protect its credentials.
5. Start with a modest schedule and page size, then verify a small export in the target.
6. Confirm that descriptor links open the intended target resources. The URLs used for service-to-service access can differ from the URLs published for users.

After changing deployment settings, restart or redeploy the Export Service if required by the hosting environment. Start with a small test export and confirm the result in the target before enabling a larger or more frequent synchronization.



## Protecting Target Data

The Export Service tracks the data it has placed under its management. It updates or removes only data it manages. Data that already exists independently in the target is left untouched. If an identifier conflicts with independently managed target data, the service reports the conflict rather than overwriting that data.


## When to Use It

Use the Export Service when a second environment needs a regularly updated copy of selected AAS data while keeping its own unrelated data safe. For example, an organization may publish selected asset information to a separate environment for viewing or downstream use.
