[**typesit**](../README.md)

***

[typesit](../globals.md) / IAccount

# Interface: IAccount

Defined in: [src/account.ts:37](https://github.com/jac4e/typesit/blob/ecabb79981ed0bfd4e8e4bf22e4c8e38a75cd8c2/src/account.ts#L37)

Core account interface representing a user account in the system.
Contains all essential user information and account state.

## Properties

### balance

> **balance**: `bigint`

Defined in: [src/account.ts:53](https://github.com/jac4e/typesit/blob/ecabb79981ed0bfd4e8e4bf22e4c8e38a75cd8c2/src/account.ts#L53)

Account balance in smallest currency unit

***

### email

> **email**: `string`

Defined in: [src/account.ts:49](https://github.com/jac4e/typesit/blob/ecabb79981ed0bfd4e8e4bf22e4c8e38a75cd8c2/src/account.ts#L49)

User's email address

***

### firstName

> **firstName**: `string`

Defined in: [src/account.ts:45](https://github.com/jac4e/typesit/blob/ecabb79981ed0bfd4e8e4bf22e4c8e38a75cd8c2/src/account.ts#L45)

User's first name

***

### gid?

> `optional` **gid**: `string`

Defined in: [src/account.ts:41](https://github.com/jac4e/typesit/blob/ecabb79981ed0bfd4e8e4bf22e4c8e38a75cd8c2/src/account.ts#L41)

Optional Google ID for OAuth integration

***

### id

> **id**: `string`

Defined in: [src/account.ts:39](https://github.com/jac4e/typesit/blob/ecabb79981ed0bfd4e8e4bf22e4c8e38a75cd8c2/src/account.ts#L39)

Unique account identifier

***

### lastName

> **lastName**: `string`

Defined in: [src/account.ts:47](https://github.com/jac4e/typesit/blob/ecabb79981ed0bfd4e8e4bf22e4c8e38a75cd8c2/src/account.ts#L47)

User's last name

***

### notify

> **notify**: `boolean`

Defined in: [src/account.ts:55](https://github.com/jac4e/typesit/blob/ecabb79981ed0bfd4e8e4bf22e4c8e38a75cd8c2/src/account.ts#L55)

Whether user has opted in to notifications

***

### role

> **role**: [`Roles`](../enumerations/Roles.md)

Defined in: [src/account.ts:51](https://github.com/jac4e/typesit/blob/ecabb79981ed0bfd4e8e4bf22e4c8e38a75cd8c2/src/account.ts#L51)

User's role determining permissions

***

### username

> **username**: `string`

Defined in: [src/account.ts:43](https://github.com/jac4e/typesit/blob/ecabb79981ed0bfd4e8e4bf22e4c8e38a75cd8c2/src/account.ts#L43)

Unique username for login
