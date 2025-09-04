[**typesit**](../README.md)

***

[typesit](../globals.md) / ITransactionDocument

# Type Alias: ITransactionDocument

> **ITransactionDocument** = `Omit`\<[`ITransaction`](../interfaces/ITransaction.md), `"id"` \| `"total"`\> & `object`

Defined in: [src/ledgers/transaction.ts:85](https://github.com/jac4e/typesit/blob/ecabb79981ed0bfd4e8e4bf22e4c8e38a75cd8c2/src/ledgers/transaction.ts#L85)

MongoDB document type for transaction storage.
Stores transaction total as string for precise decimal handling in database.

## Type Declaration

### total

> **total**: `string`

Total amount stored as string in database
