# OttenTrips

**Hospitality SaaS platform** — a data and revenue layer that lets independent,
boutique hotels own the relationship with their guests again.

## The idea

Independent hotels build up a real asset over time — a history of guests who liked
staying there — and then have almost no way to act on it. Re-engaging a past guest
directly costs the hotel nothing but effort; doing it through the OTA that originally
brought that guest costs a commission all over again, on a relationship the hotel
already earned once. And a guest who books through an OTA for the first time gets a
purely transactional stay: no reason to think of the hotel, or anything around it, as
more than a room for a few nights.

OttenTrips sits underneath a hotel's own guest data and turns it into three connected
things:

- **A reactivation channel** — the hotel reaches its own past guests directly, at
  economics no OTA channel would ever offer, for a modest commission on the booking
  that results.
- **A guest lifecycle layer** — a first-time OTA guest gets a light-touch welcome
  during the stay and an incentive to come back directly next time, turning a one-off
  booking into the start of a relationship instead of the end of one.
- **A local experience marketplace** — guests book tours, transfers, and dining through
  partner suppliers around the hotel, with revenue shared between supplier, hotel, and
  platform, and a slice returned to the guest as loyalty credit.

## What I built

A multi-tenant backend serving four sides of the same business (hotel managers,
guests, experience suppliers, and internal operations) on one shared identity and
payments layer; a data platform underneath all of it that turns messy, inconsistent
hotel exports and forwarded OTA emails into something a product can actually run
segmentation and campaigns on; web and native apps for each side of the business; and
a Stripe Connect integration that splits every booking and every experience purchase
between the parties involved automatically.

```mermaid
flowchart LR
    subgraph Sources["Sources — no PMS or OTA API available"]
        PMS["Hotel PMS export"]
        OTA["Forwarded OTA emails"]
    end
    subgraph Data["Data platform"]
        Bronze[("Bronze\nraw, as received")]
        Silver[("Silver\ntyped, resolved")]
        Gold[("Gold\nsegments & marts")]
        PMS --> Bronze
        OTA --> Bronze
        Bronze --> Silver --> Gold
    end
    subgraph Services["Service layer"]
        Hotel["Hotel service"]
        Guest["Guest service"]
        Supplier["Supplier service"]
    end
    Gold --> Hotel
    Gold --> Guest
    Hotel <--> Pay[("Stripe Connect\npayment split")]
    Guest --> Market["Experience marketplace"]
    Market --> Pay
    Hotel --> HotelApp["Hotel manager app"]
    Guest --> GuestApp["Guest app"]
    Supplier --> SupplierApp["Supplier app"]
```

## Where the hardest engineering problem turned out to be

Not the marketplace, not the payment split — the data. There's no PMS API and no OTA
API for any of this: what actually arrives is a CSV or Excel export whose column names
change by vendor and by language, and a stream of confirmation emails with no fixed
schema at all. Building a pipeline that stays correct on top of that — resolving an
unknown column layout, recognizing the same guest across five inconsistent records,
and catching a silent failure before it quietly corrupts a segment — became the part
of this project I spent the most design effort on, and the part I'm most glad to walk
through. That's what most of the docs below go deep on.

## Skills this project draws on

- Data pipeline design for sources with no fixed schema and no API (bronze/silver/gold, dbt)
- Identity resolution and deduplication across inconsistent, multi-source records
- Data quality gating and treating pipeline failure as a first-class, visible outcome
- Pipeline observability on a lean budget (dead-man's-switch monitoring, free-tier tooling)
- Multi-tenant service architecture and shared-identity design
- Payment-split integration (Stripe Connect) across a three-sided marketplace
- Cross-platform product delivery (Next.js, React Native) from a single backend

## Dig deeper

| Doc | Covers |
|---|---|
| [`architecture.md`](docs/architecture.md) | The service layer, shared domain, and multi-tenancy model |
| [`data-pipeline.md`](docs/data-pipeline.md) | End-to-end shape: sources → bronze → silver → gold |
| [`schema-resolution.md`](docs/schema-resolution.md) | Mapping unknown, heterogeneous column schemas onto a canonical model |
| [`identity-resolution.md`](docs/identity-resolution.md) | Deduplicating the same guest across visits and sources |
| [`data-quality.md`](docs/data-quality.md) | Validation, consent gating, and treating bad data as a first-class outcome |
| [`pipeline-observability.md`](docs/pipeline-observability.md) | Catching silent pipeline failures on a lean budget |
| [`business-model.md`](docs/business-model.md) | How the three revenue streams fit together |
| [`decisions/`](docs/decisions/) | Short ADRs for the trade-offs that mattered most |

## Stack

Python (FastAPI, SQLAlchemy) for the service layer · PostgreSQL · dbt for
transformation and testing · Next.js/React and React Native for the product surfaces
· Stripe Connect for the payment split.

---

This repository is a portfolio write-up — architecture, data design, and product
thinking generalized from a real system I've built. It leaves out proprietary
business terms, real user data, and production source code by design; the mechanisms
are real, the numbers are illustrative.
