[**typesit**](../README.md)

***

[typesit](../globals.md) / IAccountSettingsForm

# Type Alias: IAccountSettingsForm

> **IAccountSettingsForm** = `Omit`\<[`IAccountBaseForm`](IAccountBaseForm.md), `"role"` \| `"password"`\>

Defined in: [src/account.ts:92](https://github.com/jac4e/typesit/blob/ecabb79981ed0bfd4e8e4bf22e4c8e38a75cd8c2/src/account.ts#L92)

Form data for updating account settings.
Excludes role and password changes which require separate operations.
