# DynamicPterodactyl — Dynamic Resource Sliders

**DynamicPterodactyl** is a companion extension for the [Paymenter](https://paymenter.org/) billing system's Pterodactyl integration. It lets customers select exact **RAM, CPU, and Disk** amounts with sliders during checkout for Pterodactyl game servers, backed by real-time capacity tracking, automatic node selection, and a resource reservation system.

## Key Features

- **Dynamic resource sliders** with real-time availability from the Pterodactyl API (no caching)
- **15-minute TTL resource reservations** with pessimistic locking and idempotency
- **Three pricing models**: Linear, Tiered, and Base + Addon (pricing authority stays in Paymenter core)
- **Filament admin panel**: dashboard, reservation management, alert configuration, node monitoring, setup wizard, and audit logs
- **Graceful degradation**: extension failure never breaks the underlying product checkout

## Documentation Map

### Getting Started
- [[Getting Started]] — installation, extension bootstrap, and first-run setup
- [[Configuration]] — extension config, slider options, and alert thresholds
- [[Deployment]] — production deployment and operational guidance

### Architecture
- [[Architecture Overview]] — high-level design and component relationships
- [[Companion Extension Pattern|Architecture-Overview-Companion-Extension-Pattern]] — how the extension reuses Paymenter's Pterodactyl provisioning
- [[Real-Time Integration Strategy|Architecture-Overview-Real-Time-Integration-Strategy]] — no-cache contract with the Pterodactyl API
- [[Data Consistency Model|Architecture-Overview-Data-Consistency-Model]] — locking, idempotency, and consistency guarantees
- [[Event-Driven Architecture|Architecture-Overview-Event-Driven-Architecture]] — Paymenter lifecycle events wired into reservations
- [[Service Layer Design|Architecture-Overview-Service-Layer-Design]] — how controllers delegate to domain services

### Core Services
- [[Core Services]] — overview of the business-logic service layer
- Includes `ReservationService`, `NodeSelectionService`, `ResourceCalculationService`, `AlertService`, `SliderConfigReaderService`, and `ConfigOptionSetupService`

### API Reference
- [[API Reference]] — REST endpoints, middleware, and throttling
- Public: availability, pricing, and reservation endpoints
- Admin: reservation management and capacity monitoring

### Database
- [[Database Schema]] — tables, indexes, and Eloquent model relationships
- [[Event System]] — events, listeners, and cart/invoice/service adapters

### Operations
- [[Admin Interface]] — Filament dashboard, resources, and standalone pages
- [[Testing]] — isolated PHPUnit harness booting a real Paymenter app
- [[Troubleshooting]] — common issues and diagnostics
