[**typesit**](../README.md)

***

[typesit](../globals.md) / IAccountBaseForm

# Type Alias: IAccountBaseForm

> **IAccountBaseForm** = `Omit`\<[`IAccount`](../interfaces/IAccount.md), `"id"` \| `"balance"` \| `"gid"`\> & `object`

Defined in: [src/account.ts:83](https://github.com/jac4e/typesit/blob/ecabb79981ed0bfd4e8e4bf22e4c8e38a75cd8c2/src/account.ts#L83)

Form data for creating a new account.
Excludes generated fields like id and balance, includes password for initial setup.

## Type Declaration

### password

> **password**: `string`

Plain text password for account creation
