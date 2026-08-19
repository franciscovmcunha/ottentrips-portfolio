# Business model

Three revenue mechanisms, all running through the same guest-identity and payments
layer described in [`architecture.md`](architecture.md):

## 1. Reactivation

A hotel's own past guests — the ones already in its historical data, resolved and
segmented by the pipeline in [`data-pipeline.md`](data-pipeline.md) — are reachable
directly, at a discount the hotel funds, for a commission on the resulting booking
that's meaningfully smaller than what the same booking would cost through an OTA. The
hotel keeps materially more of the room revenue than the OTA channel would leave it,
even after the platform's cut.

## 2. Guest lifecycle for OTA arrivals

A guest who books through an OTA for the first time still gets a light-touch welcome
during their stay — a nod that they're now part of the network, a modest incentive on
their first local experience — and a voucher toward booking directly next time. No
commission is collected on that first, OTA-originated booking; the mechanism exists to
turn a one-off guest into a future reactivation guest, not to monetize the first stay.

## 3. Experience marketplace

Guests book local experiences — tours, transfers, dining — through partner suppliers
around the hotel. Revenue is split three ways: the supplier is paid their cost, the
hotel receives a share for having originated the guest, and the platform keeps the
rest, minus a small loyalty credit returned to the guest. The split is handled so that
neither the hotel nor the supplier ever sees what the other party or the platform
receives — each side only sees its own payout.

## The loyalty wallet

A percentage of every booking and every experience purchase is credited back to the
guest as loyalty currency, spendable anywhere in the network at no cost, or
cash-out-able to a bank account for a small flat fee. It's funded out of the
platform's own share of each transaction, not billed separately to hotels or
suppliers — from the guest's side, it's simply a reason coming back through the
network is worth more than booking the same room the same way twice.
