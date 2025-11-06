# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

@axa-fr/react-oidc is an OpenID Connect (OIDC) authentication library for React and vanilla JavaScript applications. It provides secure client-side authentication using the Authorization Code Grant with PKCE flow, with an optional Service Worker that keeps tokens (refresh_token and access_token) hidden from JavaScript code for enhanced security.

## Monorepo Structure

This is a monorepo with three packages:

- **`packages/react/`** - Main package `@axa-fr/react-oidc` - React components and hooks for OIDC authentication
- **`packages/vanilla/`** - `@axa-fr/vanilla-oidc` - Framework-agnostic OIDC client (copies source from react package)
- **`packages/context/`** - `@axa-fr/react-oidc-context` - Deprecated alias for react package (will be removed in v6)

The primary development happens in `packages/react/`, and `packages/vanilla/` copies the vanilla implementation during its build process.

## Common Commands

### Development (React Package)

```bash
cd packages/react
npm install
npm start              # Start demo app on http://localhost:4200
npm test               # Run tests with coverage
npm test -- --watch    # Run tests in watch mode
npm run prepare        # Build TypeScript and copy service worker files
npm run build          # Build production bundle
```

### Development (Vanilla Package)

```bash
cd packages/vanilla
npm install
npm run prepare        # Copy source from react package and build
```

### Running Tests

Tests use Jest (via react-scripts):
```bash
cd packages/react
npm test -- --runInBand --coverage --watchAll=false  # CI mode
npm test -- --watch                                   # Watch mode
npm test -- --testNamePattern="pattern"              # Run specific tests
```

## Code Architecture

### Core OIDC Implementation (`packages/react/src/oidc/vanilla/`)

This directory contains the framework-agnostic OIDC implementation built on top of `@openid/appauth`:

- **`oidc.ts`** - Main `Oidc` class that manages authentication flow:
  - Uses AppAuth-JS for OAuth/OIDC protocol implementation
  - Manages token acquisition, renewal, and storage
  - Provides event subscription mechanism for state changes
  - Factory pattern via `oidcFactory()` to support multiple authentication instances

- **`OidcServiceWorker.js`** - Service Worker that intercepts HTTP requests:
  - Catches and stores tokens before JavaScript code can access them
  - Automatically injects access tokens into requests to trusted domains
  - Provides enhanced security against XSS attacks

- **`OidcTrustedDomains.js`** - Configuration file (user-editable):
  - Defines which domains should receive access tokens
  - Organized by configuration name for multi-auth scenarios

- **`initWorker.ts`** - Service Worker initialization and communication
- **`initSession.ts`** - Session initialization and restoration logic
- **`timer.ts`** - Token renewal timing and scheduling

### React Integration (`packages/react/src/oidc/`)

React-specific components and hooks that wrap the vanilla implementation:

- **`OidcProvider.tsx`** - Main provider component:
  - Initializes OIDC instance with configuration
  - Manages authentication state and lifecycle
  - Provides customizable UI components for auth states
  - Supports multiple simultaneous authentication instances via `configurationName`

- **`ReactOidc.tsx`** - Core hooks:
  - `useOidc()` - Login/logout methods and authentication status
  - `useOidcAccessToken()` - Access token with automatic updates on renewal
  - `useOidcIdToken()` - ID token and parsed payload

- **`OidcSecure.tsx`** - Route protection:
  - `<OidcSecure>` component triggers authentication if user is not authenticated
  - `withOidcSecure()` HOC for class components

- **`User.ts`** - User information:
  - `useOidcUser()` hook for fetching user info from userinfo endpoint
  - Returns loading states and user data

- **`FetchToken.tsx`** - Fetch utilities:
  - `useOidcFetch()` hook for making authenticated requests
  - `withOidcFetch()` HOC for injecting fetch with token

### Core Components (`packages/react/src/oidc/core/`)

- **`routes/`** - Routing and callback handling:
  - `OidcRoutes.tsx` - Internal routes for OAuth callbacks
  - `withRouter.tsx` - Router abstraction using History API (router-library agnostic)
  - `route-utils.ts` - URL and path manipulation utilities

- **`default-component/`** - Default UI components for auth states:
  - `Authenticating.component.tsx` - Shown during login redirect
  - `AuthenticateError.component.tsx` - Error display
  - `SessionLost.component.tsx` - Session expiration
  - `Loading.component.tsx` - Initial loading
  - `ServiceWorkerNotSupported.component.tsx` - Browser compatibility warning
  - `SilentCallback.component.tsx` - Silent token renewal iframe

All default components can be overridden via `OidcProvider` props.

## Key Architectural Patterns

### Multi-Authentication Support

The library supports multiple simultaneous OIDC authentications:
- Each authentication has a unique `configurationName` (default: `"default"`)
- Use different `configurationName` values to authenticate to different providers or with different scopes
- Example: Authenticate with one set of scopes, then acquire additional "payment" scope for payment operations

### Event System

The `Oidc` class uses a subscription-based event system:
- Events: `token_acquired`, `token_renewed`, `logout_from_another_tab`, `logout_from_same_tab`, `token_timer`, `service_worker_not_supported`, `silent_signin_error`, etc.
- React hooks automatically subscribe/unsubscribe to update state
- Access via `oidc.subscriveEvents(callback)` and `oidc.removeEventSubscription(subscriptionId)`

### Service Worker vs. Non-Service Worker Mode

- **Service Worker mode** (recommended, `service_worker_only: true`):
  - Tokens never accessible to JavaScript
  - Service worker auto-injects tokens into requests to trusted domains
  - Enhanced security against XSS

- **Non-Service Worker mode**:
  - Tokens stored in memory only (lost on refresh)
  - Manual token injection required
  - Fallback for browsers without service worker support

### Token Management

- Tokens are automatically refreshed before expiration
- Configurable refresh timing via `refresh_time_before_tokens_expiration_in_second`
- Silent token renewal via hidden iframe (if `silent_redirect_uri` configured)
- Synchronization across tabs via service worker or storage events

## Important Implementation Details

### Service Worker Files

Two service worker files must be copied to the public directory:
- `OidcServiceWorker.js` - The worker itself (should NOT be modified)
- `OidcTrustedDomains.js` - Configuration (user edits this)

The `npm run copy` script (and `prepare` script) handles this. In apps using this library, users should add similar copy tasks to their `package.json`.

### TypeScript Build Process

- Source in `packages/react/src/oidc/` (TypeScript)
- Compiled to `packages/react/dist/` (JavaScript)
- Service worker files copied to `dist/` during `prepare`
- Vanilla package copies source files from react package before building

### Testing Approach

- Tests use `@testing-library/react` for component testing
- Snapshot tests in `__snapshots__/` directories
- Mock Service Worker (`msw`) for API mocking
- Coverage collected via `--coverage` flag

## Important Configuration

### OIDC Configuration Shape

```typescript
{
  client_id: string,                                  // OIDC client ID
  redirect_uri: string,                              // OAuth callback URL
  silent_redirect_uri?: string,                      // Silent renewal callback URL
  scope: string,                                     // OAuth scopes (include 'offline_access' for refresh token)
  authority: string,                                 // OIDC provider URL
  authority_configuration?: AuthorityConfiguration,  // Manual endpoint configuration
  service_worker_relative_url?: string,             // Path to service worker
  service_worker_only?: boolean,                    // Require service worker mode
  refresh_time_before_tokens_expiration_in_second?: number,
  silent_signin_timeout?: number,
  extras?: StringMap,                               // Extra auth request params
  token_request_extras?: StringMap                  // Extra token request params
}
```

## Development Workflow

When working on this codebase:

1. Make changes in `packages/react/src/oidc/` (this is the source of truth)
2. If modifying vanilla implementation, changes will automatically propagate to `packages/vanilla/` via its copy script
3. Run tests in `packages/react/` to validate changes
4. The demo app in `packages/react/src/` can be used for manual testing

## Migration Notes

- V4 was a complete rewrite switching from `oidc-client` to `@openid/appauth`
- V5 renamed `@axa-fr/react-oidc-context` to `@axa-fr/react-oidc`
- V6 will remove deprecated packages entirely
- See migration guides: `MIGRATION_GUIDE_V3_TO_V4.md`, `MIGRATION_GUIDE_V3_TO_V5.md`, `MIGRATION_GUIDE_V4_TO_V5.md`
