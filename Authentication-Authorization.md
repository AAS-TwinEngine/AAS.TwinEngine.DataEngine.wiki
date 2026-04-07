## Overview

AAS.TwinEngine uses a defense-in-depth approach for security. Authentication verifies who is calling the system, and authorization decides what that caller can access.

For public documentation, the key point is this: every deployment must enforce authentication and authorization at all exposed entry points.

## Security Architecture (Public View)

The diagram below shows a readable, public-safe view of the security flow and trust boundaries.

```mermaid
graph TB
	subgraph External[External Zone]
		Client[Client Applications]
		Admin[Admins and Modellers]
		IdP[Identity Provider]
	end

	subgraph Access[Access Layer]
		APIGW[API Gateway]
	end

	subgraph Core[Application Layer]
		DE[DataEngine]
		TR[Template Repository]
		REG[Registries]
		PLG[Plugins]
	end

	subgraph Data[Protected Data Layer]
		DS[Business Data Sources]
	end

	Client -->|API request with token| APIGW
	Admin -->|Management/API usage| APIGW
	Admin -->|Login| IdP

	APIGW --> DE
	APIGW --> TR

	IdP -. token validation .-> DE
	IdP -. token validation .-> TR
	IdP -. token validation .-> REG

	DE -->|mapped headers + request context| TR
	DE -->|mapped headers + request context| REG
	DE -->|mapped headers + request context| PLG

	PLG -->|authorized data access| DS
```

### How to Read This Flow

1. Users or clients authenticate and obtain tokens through the Identity Provider.
2. API traffic enters through the API Gateway as the first control point.
3. DataEngine processes requests and forwards only configured headers to downstream services.
4. Repository and Registry components enforce their own endpoint authorization policies.
5. Plugins make final authorization decisions before accessing business data.

Key idea:

- Security is layered, and each layer adds protection.
- Plugins are the final enforcement point for real data access.
- Correct configuration is essential; weak configuration can bypass intended controls.

## Security Layers (High Level)

- API Gateway layer: traffic filtering, TLS termination, and basic request protection.
- DataEngine layer: token handling and controlled header forwarding.
- Registry/Repository layer: endpoint-level policy enforcement.
- Plugin layer: final authorization decision before accessing business data.

## How DataEngine Handles Header Forwarding

DataEngine forwards selected inbound headers to downstream services based on explicit mappings.

Key behavior:

- Mapping is configured per destination, for example Template Repository, Registry, or Plugin.
- Each mapping defines source header, target header, and whether it is required.
- If a required header is missing, the request can be rejected before forwarding.
- Forward only what is needed, especially for security-sensitive headers.

### Header Forwarding Flow

```mermaid
flowchart LR
		Client[Client Request] --> APIGW[API Gateway]
		APIGW --> DE[DataEngine]

		DE --> MAP[Header Mapping Rules]
		MAP --> SAN[Validation and Sanitization]

		SAN --> TR[Template Repository]
		SAN --> REG[Registry]
		SAN --> PLG[Plugin]

		TR --> RESP[Response]
		REG --> RESP
		PLG --> RESP
		RESP --> Client
```

### Minimal Mapping Example

```yaml
header-mappings:
  template-repository:
    - source: Authorization
      target: Authorization
      required: true
  plugins:
    plugin1:
      - source: Authorization
        target: X-Auth-Token
        required: false
```

Public guidance:

- Keep mappings explicit and destination-specific.
- Avoid forwarding broad identity context unless required.
- Review required headers carefully to avoid accidental request rejection.

## RBAC and ABAC

### RBAC (Role-Based Access Control)

- Access is granted by role (for example, reader, writer, admin).
- Easy to understand and maintain for stable permission models.

### ABAC (Attribute-Based Access Control)

- Access is granted by evaluating attributes (user claims, resource attributes, action context).
- Better for fine-grained, policy-driven scenarios.

## BaSyx Java and BaSyx Go (Authorization Model)

- BaSyx Java deployments are commonly configured with RBAC-based authorization patterns.
- BaSyx Go deployments commonly use ABAC policies aligned with IDTA access-rule concepts.

Both models can be secure when configured correctly. Choose the model based on policy complexity, governance requirements, and operational maturity.

## Public Best Practices

- Do not expose core services publicly without authentication enabled.
- Use least-privilege roles and policies.
- Keep secrets and tokens out of repository files.
- Validate authorization behavior for both allowed and denied cases.
- Re-validate after every infrastructure or configuration change.
