[**typesit**](../README.md)

***

[typesit](../globals.md) / IAccountDocument

# Type Alias: IAccountDocument

> **IAccountDocument** = `Omit`\<[`IAccount`](../interfaces/IAccount.md), `"id"` \| `"balance"`\> & `Document` & `object`

Defined in: [src/account.ts:72](https://github.com/jac4e/typesit/blob/ecabb79981ed0bfd4e8e4bf22e4c8e38a75cd8c2/src/account.ts#L72)

MongoDB document type for account storage.
Extends IAccount with database-specific fields and excludes client-only properties.

## Type Declaration

### hash

> **hash**: `string`

Password hash for authentication

### sessionid

> **sessionid**: `string`

Current session identifier
