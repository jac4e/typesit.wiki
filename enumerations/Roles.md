[**typesit**](../README.md)

***

[typesit](../globals.md) / Roles

# Enumeration: Roles

Defined in: [src/account.ts:22](https://github.com/jac4e/typesit/blob/ecabb79981ed0bfd4e8e4bf22e4c8e38a75cd8c2/src/account.ts#L22)

Enumeration of user roles with different permission levels.
Roles determine what actions a user can perform in the system.

## Enumeration Members

### Admin

> **Admin**: `"admin"`

Defined in: [src/account.ts:30](https://github.com/jac4e/typesit/blob/ecabb79981ed0bfd4e8e4bf22e4c8e38a75cd8c2/src/account.ts#L30)

Admin account - full system access

***

### Member

> **Member**: `"member"`

Defined in: [src/account.ts:26](https://github.com/jac4e/typesit/blob/ecabb79981ed0bfd4e8e4bf22e4c8e38a75cd8c2/src/account.ts#L26)

Verified club member account - standard access

***

### NonMember

> **NonMember**: `"nonMember"`

Defined in: [src/account.ts:28](https://github.com/jac4e/typesit/blob/ecabb79981ed0bfd4e8e4bf22e4c8e38a75cd8c2/src/account.ts#L28)

Verified non-member account - limited access

***

### Unverified

> **Unverified**: `"unverified"`

Defined in: [src/account.ts:24](https://github.com/jac4e/typesit/blob/ecabb79981ed0bfd4e8e4bf22e4c8e38a75cd8c2/src/account.ts#L24)

Unverified account created through registration form - limited access
