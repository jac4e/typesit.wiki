[**typesit**](../README.md)

***

[typesit](../globals.md) / IRefill

# Interface: IRefill

Defined in: [src/ledgers/refill.ts:54](https://github.com/jac4e/typesit/blob/ecabb79981ed0bfd4e8e4bf22e4c8e38a75cd8c2/src/ledgers/refill.ts#L54)

Complete refill record representing a processed or in-progress refill operation.
Contains all information needed to track refill requests through their lifecycle.

## Properties

### account

> **account**: `string`

Defined in: [src/ledgers/refill.ts:58](https://github.com/jac4e/typesit/blob/ecabb79981ed0bfd4e8e4bf22e4c8e38a75cd8c2/src/ledgers/refill.ts#L58)

Account ID that will receive the refill credit

***

### amount

> **amount**: `bigint`

Defined in: [src/ledgers/refill.ts:64](https://github.com/jac4e/typesit/blob/ecabb79981ed0bfd4e8e4bf22e4c8e38a75cd8c2/src/ledgers/refill.ts#L64)

Amount to be credited to user account (in smallest currency unit)

***

### cost

> **cost**: `bigint`

Defined in: [src/ledgers/refill.ts:66](https://github.com/jac4e/typesit/blob/ecabb79981ed0bfd4e8e4bf22e4c8e38a75cd8c2/src/ledgers/refill.ts#L66)

Total cost charged to user including processing fees (in smallest currency unit)

***

### dateCreated

> **dateCreated**: `Date`

Defined in: [src/ledgers/refill.ts:68](https://github.com/jac4e/typesit/blob/ecabb79981ed0bfd4e8e4bf22e4c8e38a75cd8c2/src/ledgers/refill.ts#L68)

Timestamp when refill request was created

***

### dateUpdated

> **dateUpdated**: `Date`

Defined in: [src/ledgers/refill.ts:70](https://github.com/jac4e/typesit/blob/ecabb79981ed0bfd4e8e4bf22e4c8e38a75cd8c2/src/ledgers/refill.ts#L70)

Timestamp when refill status was last updated

***

### id

> **id**: `string`

Defined in: [src/ledgers/refill.ts:56](https://github.com/jac4e/typesit/blob/ecabb79981ed0bfd4e8e4bf22e4c8e38a75cd8c2/src/ledgers/refill.ts#L56)

Unique refill identifier

***

### method

> **method**: [`RefillMethods`](../enumerations/RefillMethods.md)

Defined in: [src/ledgers/refill.ts:60](https://github.com/jac4e/typesit/blob/ecabb79981ed0bfd4e8e4bf22e4c8e38a75cd8c2/src/ledgers/refill.ts#L60)

Payment method used for this refill

***

### note?

> `optional` **note**: `string`

Defined in: [src/ledgers/refill.ts:74](https://github.com/jac4e/typesit/blob/ecabb79981ed0bfd4e8e4bf22e4c8e38a75cd8c2/src/ledgers/refill.ts#L74)

Optional notes about the refill (error messages, admin comments, etc.)

***

### reference

> **reference**: `string`

Defined in: [src/ledgers/refill.ts:62](https://github.com/jac4e/typesit/blob/ecabb79981ed0bfd4e8e4bf22e4c8e38a75cd8c2/src/ledgers/refill.ts#L62)

External reference ID from payment processor or receipt

***

### status

> **status**: [`RefillStatus`](../enumerations/RefillStatus.md)

Defined in: [src/ledgers/refill.ts:72](https://github.com/jac4e/typesit/blob/ecabb79981ed0bfd4e8e4bf22e4c8e38a75cd8c2/src/ledgers/refill.ts#L72)

Current processing status of the refill
