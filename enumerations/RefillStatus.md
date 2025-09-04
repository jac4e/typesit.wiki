[**typesit**](../README.md)

***

[typesit](../globals.md) / RefillStatus

# Enumeration: RefillStatus

Defined in: [src/ledgers/refill.ts:39](https://github.com/jac4e/typesit/blob/ecabb79981ed0bfd4e8e4bf22e4c8e38a75cd8c2/src/ledgers/refill.ts#L39)

Enumeration of refill processing statuses.
Tracks the lifecycle of refill requests from initiation to completion.

## Enumeration Members

### Cancelled

> **Cancelled**: `"cancelled"`

Defined in: [src/ledgers/refill.ts:47](https://github.com/jac4e/typesit/blob/ecabb79981ed0bfd4e8e4bf22e4c8e38a75cd8c2/src/ledgers/refill.ts#L47)

Refill cancelled by user or system before completion

***

### Complete

> **Complete**: `"complete"`

Defined in: [src/ledgers/refill.ts:43](https://github.com/jac4e/typesit/blob/ecabb79981ed0bfd4e8e4bf22e4c8e38a75cd8c2/src/ledgers/refill.ts#L43)

Refill successfully processed and credited to account

***

### Failed

> **Failed**: `"failed"`

Defined in: [src/ledgers/refill.ts:45](https://github.com/jac4e/typesit/blob/ecabb79981ed0bfd4e8e4bf22e4c8e38a75cd8c2/src/ledgers/refill.ts#L45)

Refill processing failed (payment declined, technical error, etc.)

***

### Pending

> **Pending**: `"pending"`

Defined in: [src/ledgers/refill.ts:41](https://github.com/jac4e/typesit/blob/ecabb79981ed0bfd4e8e4bf22e4c8e38a75cd8c2/src/ledgers/refill.ts#L41)

Refill initiated but not yet processed
