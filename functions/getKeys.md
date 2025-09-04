[**typesit**](../README.md)

***

[typesit](../globals.md) / getKeys

# Function: getKeys()

> **getKeys**\<`Type`\>(`obj`): [`UnionKeys`](../type-aliases/UnionKeys.md)\<`Type`\>[]

Defined in: [src/index.ts:82](https://github.com/jac4e/typesit/blob/ecabb79981ed0bfd4e8e4bf22e4c8e38a75cd8c2/src/index.ts#L82)

Returns an array of object keys in the order they are defined in the interface.
This function provides type-safe key extraction that maintains the original 
interface definition order, which is crucial for enumeration consistency.

## Type Parameters

### Type

`Type`

The type of the object to extract keys from

## Parameters

### obj

`Type`

The object to extract keys from

## Returns

[`UnionKeys`](../type-aliases/UnionKeys.md)\<`Type`\>[]

Array of keys in interface definition order

## Example

```typescript
const account: IAccount = { id: '1', username: 'user', ... };
const keys = getKeys(account); // ['id', 'gid', 'username', ...]
```
