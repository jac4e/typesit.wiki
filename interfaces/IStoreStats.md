[**typesit**](../README.md)

***

[typesit](../globals.md) / IStoreStats

# Interface: IStoreStats

Defined in: [src/stats.ts:99](https://github.com/jac4e/typesit/blob/ecabb79981ed0bfd4e8e4bf22e4c8e38a75cd8c2/src/stats.ts#L99)

Store performance statistics and rankings.
Provides insights into best-selling products and top customers.

## Properties

### rankedBuyers

> **rankedBuyers**: `object`[]

Defined in: [src/stats.ts:110](https://github.com/jac4e/typesit/blob/ecabb79981ed0bfd4e8e4bf22e4c8e38a75cd8c2/src/stats.ts#L110)

Customers ranked by spending amount (highest to lowest)

#### amountSpent

> **amountSpent**: `number`

Total amount spent by this user

#### id

> **id**: `string`

User account identifier

#### username

> **username**: `string`

User's display name/username

***

### rankedProducts

> **rankedProducts**: `object`[]

Defined in: [src/stats.ts:101](https://github.com/jac4e/typesit/blob/ecabb79981ed0bfd4e8e4bf22e4c8e38a75cd8c2/src/stats.ts#L101)

Products ranked by sales volume (highest to lowest)

#### amountSold

> **amountSold**: `number`

Total quantity sold

#### name

> **name**: `string`

Product name

#### price

> **price**: `number`

Current selling price
