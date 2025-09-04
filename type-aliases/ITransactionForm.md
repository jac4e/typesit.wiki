[**typesit**](../README.md)

***

[typesit](../globals.md) / ITransactionForm

# Type Alias: ITransactionForm

> **ITransactionForm** = `Omit`\<[`ITransaction`](../interfaces/ITransaction.md), `"id"` \| `"date"` \| `"total"`\> & `object`

Defined in: [src/ledgers/transaction.ts:76](https://github.com/jac4e/typesit/blob/ecabb79981ed0bfd4e8e4bf22e4c8e38a75cd8c2/src/ledgers/transaction.ts#L76)

Form data for creating a new transaction.
Excludes system-generated fields like ID and timestamp.

## Type Declaration

### total

> **total**: `string`

Total amount as string for form input validation
