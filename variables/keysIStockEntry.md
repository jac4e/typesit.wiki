[**typesit**](../README.md)

***

[typesit](../globals.md) / keysIStockEntry

# Variable: keysIStockEntry

> `const` **keysIStockEntry**: (keyof StockEntryBase \| `"cost"`)[]

Defined in: [src/ledgers/stock.ts:586](https://github.com/jac4e/typesit/blob/ecabb79981ed0bfd4e8e4bf22e4c8e38a75cd8c2/src/ledgers/stock.ts#L586)

Utility array containing all keys of the IStockEntry interface.

This exported constant provides a runtime array of all property keys
that exist on the IStockEntry interface, useful for dynamic property
access, validation, or iteration.

## Example

```typescript
// Iterating over all stock entry properties
keysIStockEntry.forEach(key => {
  console.log(`Stock entry has property: ${key}`);
});

// Validating object has all required keys
const hasAllKeys = keysIStockEntry.every(key => key in entryObject);
```
