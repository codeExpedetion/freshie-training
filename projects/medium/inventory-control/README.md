# Medium Project: Inventory control system

Build an inventory app for a fictional small shop or equipment room. Track stock changes as records so the current quantity can be explained.

**Suggested time:** 2–3 weeks  
**Suggested roles:** Inventory manager, staff member, read-only viewer

## Core user flows

- Staff add items with SKU, name, category, supplier, and reorder threshold.
- Staff record stock received, stock used, and corrections with a reason.
- The app shows current quantity, recent movements, and items below their reorder threshold.
- Managers can edit item details and export a filtered inventory report.
- Read-only viewers can see inventory but cannot change it.

## Minimum requirements

- Model items, suppliers, stock movements, and users or roles.
- Calculate current quantity from an initial count and movement records, or document another consistent approach.
- Reject invalid quantities and prevent accidental duplicate movement submission.
- Keep an audit trail with actor, timestamp, movement type, amount, and reason.
- Enforce authorization on the server and test role boundaries and quantity rules.
- Support search, category filtering, pagination, and empty/error states.
- Use fictional records; do not connect to real suppliers or purchasing systems.

## Suggested milestones

1. Item list and detail pages.
2. Stock movement entry and quantity calculation.
3. Low-stock view and role checks.
4. Tests, report export, and reviewer instructions.

## Stretch ideas

Barcode lookup using sample codes, a mock purchase order, CSV import with validation, or a chart of stock changes.
