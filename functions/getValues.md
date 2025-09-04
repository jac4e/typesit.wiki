[**typesit**](../README.md)

***

[typesit](../globals.md) / getValues

# Function: getValues()

> **getValues**\<`Type`\>(`obj`): [`UnionValues`](../type-aliases/UnionValues.md)\<`Type`\>[]

Defined in: [src/index.ts:119](https://github.com/jac4e/typesit/blob/ecabb79981ed0bfd4e8e4bf22e4c8e38a75cd8c2/src/index.ts#L119)

Returns an array of object values in the order they are defined in the interface.
This function provides type-safe value extraction that maintains the original
interface definition order, matching the order of keys returned by getKeys().

## Type Parameters

### Type

`Type`

The type of the object to extract values from

## Parameters

### obj

`Type`

The object to extract values from

## Returns

[`UnionValues`](../type-aliases/UnionValues.md)\<`Type`\>[]

Array of values in interface definition order

## Example

```typescript
const account: IAccount = { id: '1', username: 'user', ... };
const values = getValues(account); // ['1', undefined, 'user', ...]
```
