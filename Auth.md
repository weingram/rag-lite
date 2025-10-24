# Auth.md

This file defines the authorization model for vibecoding.

## Enforcement
- Authorization is enforced via middleware and dependency injection.
- Every API route must include an authorization dependency.

## Data-Level Rules
- Row-level authorization enforced in repository layer.
- Tenants may only access their own data; no cross-tenant queries allowed.

## Policies
- Admins can act on all users in their tenant.
- Regular users can act only on their own resources.
- Service accounts may only access explicitly whitelisted resources.

## Usage in Codegen
When generating code:
- Always check `AuthService` dependency in API endpoints.
- Always enforce row-level filters in queries.
- Reference this file in `Claude.md` of affected domains.
