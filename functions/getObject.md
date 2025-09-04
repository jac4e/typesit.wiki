[**typesit**](../README.md)

***

[typesit](../globals.md) / getObject

# Function: getObject()

> **getObject**\<`Type`\>(`item`): `object`[]

Defined in: [src/index.ts:207](https://github.com/jac4e/typesit/blob/ecabb79981ed0bfd4e8e4bf22e4c8e38a75cd8c2/src/index.ts#L207)

Creates an array of key-value pair objects from the given object.
Combines the results of getKeys() and getValues() to provide a structured
representation of the object's properties in interface definition order.

## Type Parameters

### Type

`Type` *extends* `AvailableTypes`

The type extending AvailableTypes to create objects from

## Parameters

### item

`Type`

The object to convert to key-value pairs

## Returns

`object`[]

Array of objects containing key and value properties

## Example

```typescript
const account: IAccount = { id: '1', username: 'user', ... };
const objects = getObject(account); 
// [{ key: 'id', value: '1' }, { key: 'gid', value: undefined }, ...]
```
