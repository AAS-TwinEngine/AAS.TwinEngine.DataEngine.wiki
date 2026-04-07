## Why This Matters

Misconfigured Registry or Repository endpoints can expose metadata and operational APIs to unauthorized users.

Public guidance: treat missing authentication/authorization as a critical deployment defect.

## Common Risks

- Authentication disabled or not enforced on exposed endpoints.
- Wrong issuer/JWK/trust configuration for token validation.
- Overly permissive RBAC/ABAC policy definitions.
- Unnecessary host-port exposure for internal services.
- Default credentials left unchanged.

## Minimum Secure Baseline

- Enable authentication and authorization for registry and repository endpoints.
- Keep internal services on private networks and expose only required ingress.
- Apply least-privilege access rules.
- Use TLS for non-local environments.
- Rotate secrets and avoid hardcoded credentials.

## Header Forwarding Guidance

If DataEngine forwards headers downstream:

- Forward only required headers.
- Keep Authorization mapping explicit.
- Avoid forwarding broad identity context unless required.

## DataEngine Configuration Example

Small DataEngine environment example for routing and secure header forwarding:

```yaml
environment:
	- AasEnvironment__AasEnvironmentRepositoryBaseUrl=http://template-repository:8081
	- AasEnvironment__AasRegistryBaseUrl=http://aas-template-registry:8080
	- AasEnvironment__SubModelRegistryBaseUrl=http://sm-template-registry:8080

	- HeaderForwarding__HeaderMappings__TemplateRepository__0__Source=Authorization
	- HeaderForwarding__HeaderMappings__TemplateRepository__0__Target=Authorization
	- HeaderForwarding__HeaderMappings__TemplateRepository__0__Required=true

	- HeaderForwarding__HeaderMappings__TemplateRegistry__0__Source=Authorization
	- HeaderForwarding__HeaderMappings__TemplateRegistry__0__Target=Authorization
	- HeaderForwarding__HeaderMappings__TemplateRegistry__0__Required=true

	- HeaderForwarding__HeaderMappings__Plugins__Plugin1__0__Source=Authorization
	- HeaderForwarding__HeaderMappings__Plugins__Plugin1__0__Target=X-Auth-Token
	- HeaderForwarding__HeaderMappings__Plugins__Plugin1__0__Required=false
```

This pattern keeps DataEngine forwarding explicit per destination and prevents accidental over-forwarding.

## Java-Oriented Example (RBAC Pattern)

Typical deployment pattern includes:

- Authorization enabled on BaSyx services.
- Role-based access rules from a mounted policy file.
- Keycloak/OIDC token validation configured via issuer or JWK settings.

Small RBAC rule example:

```json
[
	{
		"role": "viewer",
		"action": "READ",
		"targetInformation": {
			"@type": "aas",
			"aasId": "*"
		}
	},
	{
		"role": "admin",
		"action": "WRITE",
		"targetInformation": {
			"@type": "submodel",
			"submodelId": "*",
			"submodelElementIdShortPath": "*"
		}
	}
]
```

## Go-Oriented Example (ABAC Pattern)

Typical deployment pattern includes:

- ABAC enabled on service components.
- Access rules loaded from an external policy file.
- OIDC trustlist configured for allowed issuer/audience/scope.

Small ABAC rule example:

```json
{
	"AllAccessPermissionRules": {
		"DEFATTRIBUTES": [
			{ "name": "role_attr", "attributes": [{ "CLAIM": "role" }] }
		],
		"DEFOBJECTS": [
			{ "name": "registry_routes", "objects": [{ "ROUTE": "/shell-descriptors" }, { "ROUTE": "/shell-descriptors/*" }] }
		],
		"DEFACLS": [
			{ "name": "viewer_read", "acl": { "USEATTRIBUTES": "role_attr", "RIGHTS": ["READ"], "ACCESS": "ALLOW" } }
		],
		"DEFFORMULAS": [
			{ "name": "is_viewer", "formula": { "$eq": [{ "$attribute": { "CLAIM": "role" } }, { "$strVal": "viewer" }] } }
		],
		"rules": [
			{ "USEACL": "viewer_read", "USEOBJECTS": ["registry_routes"], "USEFORMULA": "is_viewer" }
		]
	}
}
```

## Validation Checklist

- Unauthorized request is denied.
- Valid role/attribute-based request is allowed.
- Over-privileged actions are denied.
- No unnecessary ports are exposed.
- No default secrets remain.

## Final Note

Security failures in this area are usually configuration-driven. Re-check policy files, trust configuration, and endpoint exposure after every deployment update.
