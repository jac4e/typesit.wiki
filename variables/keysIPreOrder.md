[**typesit**](../README.md)

***

[typesit](../globals.md) / keysIPreOrder

# Variable: keysIPreOrder

> `const` **keysIPreOrder**: keyof [`IPreOrder`](../interfaces/IPreOrder.md)[]

Defined in: [src/ledgers/preorders.ts:227](https://github.com/jac4e/typesit/blob/ecabb79981ed0bfd4e8e4bf22e4c8e38a75cd8c2/src/ledgers/preorders.ts#L227)

Compile-time generated array of IPreOrder interface keys in definition order.

This constant provides the exact property names of the IPreOrder interface
in the order they are defined. Useful for creating forms, tables, or other
UI components that need to iterate over object properties consistently.

## Constant

keysIPreOrder

## Example

```typescript
// Creating a dynamic table header
const tableHeaders = keysIPreOrder.map(key => ({
  field: key,
  label: formatLabel(key),
  sortable: key !== 'id'
}));

// Iterating over order properties
keysIPreOrder.forEach(key => {
  if (preOrder[key] !== undefined) {
    console.log(`${key}: ${preOrder[key]}`);
  }
});
```
