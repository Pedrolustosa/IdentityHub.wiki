# Client Application

## Technologies and structure

The client is a Single Page Application built with Angular 22 and TypeScript. Its main structure is under `IdentityHubClient/src/app/`:

- `core/`: services, guards, interceptors, models, and validators.
- `features/`: features isolated by directory.
- `layout/`: main layout, navbar, and sidebar.
- `shared/`: reusable components.

## User experience

The technical audit report describes:

- Layout with sidebar and navbar.
- Navigation controlled by user permissions.
- Portuguese and English internationalization through ngx-translate.
- Light and dark themes, following the system preference until the user selects an option.
- Toast notifications and HTTP error mapping by code.
- OnPush components and signals.
- Local avatar cropping at 256 × 256 pixels, with initials as a fallback.

## PWA and caching

The application can be installed as a PWA. The application shell is cached, while the API is not cached; the documentation mentions using `ngsw-bypass` to prevent API calls from being cached.

## Client tests

Tests use Vitest and jsdom. The documentation indicates coverage for services, guards, components, and translation-key parity.

## Screenshots

The README and technical audit report include screenshots of sign-in, 2FA sign-in, dashboards, user management, roles, access simulator, audit log, sessions, API keys, OIDC applications, consent, profile, and 2FA setup.

See [`docs/client-app.md`](https://github.com/Pedrolustosa/IdentityHub/blob/master/docs/client-app.md) for additional details.
