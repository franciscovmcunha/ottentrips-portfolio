# Architecture overview

## Four services, one shared identity

The backend is split into one service per side of the business — a hotel-facing
service, a guest-facing service, a supplier-facing service, and an internal
operations service — each with its own routes, its own concerns, and its own rate of
change. All four sit on the same PostgreSQL database and share one domain layer:
identity, payments, and messaging.

Splitting by *who talks to it* rather than building one monolith kept each service
small enough to reason about on its own, without losing the one thing that actually
has to be shared: a guest is the same person whether they're interacting through a
hotel's reactivation campaign, the marketplace, or a support message — never a
different record per surface.

## Identity: two layers, on purpose

A guest has a local record scoped to a single hotel (the record ingestion actually
produces, per [`identity-resolution.md`](identity-resolution.md)) and a global identity
that spans every hotel and every supplier they interact with. Loyalty balance, booking
history, and conversation threads all key off the global identity — never the local
one — so the same guest staying at two different hotels in the network still has one
loyalty wallet, not two.

## Multi-tenancy

Every operational table carries a tenant column (which hotel, which supplier), and
row-level access is enforced at the database layer, not just in application code — a
query bug in one service can't leak another tenant's rows even if it tries to.
Tenancy is by column, not by schema-per-tenant; at this project's scale that trade-off
is the right one (see [`decisions/`](decisions/) for why).

## Messaging stays partitioned by relationship

A guest, a hotel, and a supplier can all end up in conversation with the platform or
with each other, and those threads are kept structurally separate — a support
conversation between a hotel and the platform never shares a thread, or a database
row, with a guest's conversation about their stay. Isolating this at the data model
avoids an entire category of "wrong message went to the wrong audience" bugs.

## The product surfaces this feeds

Each service has a corresponding web app (and, for the two most operationally
critical roles, a native app) — a hotel manager's dashboard, a guest-facing site and
app, and a supplier's booking/QR-validation console — all generated from the same
OpenAPI contracts the services expose, so the client and the backend can't silently
drift out of sync.
