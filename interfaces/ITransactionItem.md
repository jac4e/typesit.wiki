[**typesit**](../README.md)

***

[typesit](../globals.md) / ITransactionItem

# Interface: ITransactionItem

Defined in: [src/ledgers/transaction.ts:38](https://github.com/jac4e/typesit/blob/ecabb79981ed0bfd4e8e4bf22e4c8e38a75cd8c2/src/ledgers/transaction.ts#L38)

Represents an individual item or service within a transaction.
Provides detailed breakdown of transaction components with pricing information.

## Properties

### amount

> **amount**: `string`

Defined in: [src/ledgers/transaction.ts:46](https://github.com/jac4e/typesit/blob/ecabb79981ed0bfd4e8e4bf22e4c8e38a75cd8c2/src/ledgers/transaction.ts#L46)

Quantity purchased as string for precise decimal representation

***

### description?

> `optional` **description**: `string`

Defined in: [src/ledgers/transaction.ts:42](https://github.com/jac4e/typesit/blob/ecabb79981ed0bfd4e8e4bf22e4c8e38a75cd8c2/src/ledgers/transaction.ts#L42)

Optional detailed description of the item

***

### name

> **name**: `string`

Defined in: [src/ledgers/transaction.ts:40](https://github.com/jac4e/typesit/blob/ecabb79981ed0bfd4e8e4bf22e4c8e38a75cd8c2/src/ledgers/transaction.ts#L40)

Product or service name

***

### price

> **price**: `string`

Defined in: [src/ledgers/transaction.ts:44](https://github.com/jac4e/typesit/blob/ecabb79981ed0bfd4e8e4bf22e4c8e38a75cd8c2/src/ledgers/transaction.ts#L44)

Unit price as string for precise decimal representation

***

### total

> **total**: `string`

Defined in: [src/ledgers/transaction.ts:48](https://github.com/jac4e/typesit/blob/ecabb79981ed0bfd4e8e4bf22e4c8e38a75cd8c2/src/ledgers/transaction.ts#L48)

Total cost for this item (price × amount) as string
