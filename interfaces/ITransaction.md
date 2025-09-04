[**typesit**](../README.md)

***

[typesit](../globals.md) / ITransaction

# Interface: ITransaction

Defined in: [src/ledgers/transaction.ts:55](https://github.com/jac4e/typesit/blob/ecabb79981ed0bfd4e8e4bf22e4c8e38a75cd8c2/src/ledgers/transaction.ts#L55)

Complete transaction record representing a financial operation.
Contains all information needed for accounting, auditing, and reporting.

## Properties

### accountId

> **accountId**: `string`

Defined in: [src/ledgers/transaction.ts:61](https://github.com/jac4e/typesit/blob/ecabb79981ed0bfd4e8e4bf22e4c8e38a75cd8c2/src/ledgers/transaction.ts#L61)

Account ID that this transaction affects

***

### date

> **date**: `string` \| `Date`

Defined in: [src/ledgers/transaction.ts:57](https://github.com/jac4e/typesit/blob/ecabb79981ed0bfd4e8e4bf22e4c8e38a75cd8c2/src/ledgers/transaction.ts#L57)

Timestamp when the transaction occurred

***

### id

> **id**: `string`

Defined in: [src/ledgers/transaction.ts:59](https://github.com/jac4e/typesit/blob/ecabb79981ed0bfd4e8e4bf22e4c8e38a75cd8c2/src/ledgers/transaction.ts#L59)

Unique transaction identifier

***

### products

> **products**: [`ITransactionItem`](ITransactionItem.md)[]

Defined in: [src/ledgers/transaction.ts:67](https://github.com/jac4e/typesit/blob/ecabb79981ed0bfd4e8e4bf22e4c8e38a75cd8c2/src/ledgers/transaction.ts#L67)

Array of items/services included in this transaction

***

### reason

> **reason**: `string`

Defined in: [src/ledgers/transaction.ts:65](https://github.com/jac4e/typesit/blob/ecabb79981ed0bfd4e8e4bf22e4c8e38a75cd8c2/src/ledgers/transaction.ts#L65)

Human-readable description of the transaction purpose

***

### total

> **total**: `bigint`

Defined in: [src/ledgers/transaction.ts:69](https://github.com/jac4e/typesit/blob/ecabb79981ed0bfd4e8e4bf22e4c8e38a75cd8c2/src/ledgers/transaction.ts#L69)

Total transaction amount in smallest currency unit

***

### type

> **type**: [`TransactionType`](../enumerations/TransactionType.md)

Defined in: [src/ledgers/transaction.ts:63](https://github.com/jac4e/typesit/blob/ecabb79981ed0bfd4e8e4bf22e4c8e38a75cd8c2/src/ledgers/transaction.ts#L63)

Type of transaction (debit or credit)
