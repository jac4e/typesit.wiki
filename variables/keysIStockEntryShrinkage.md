[**typesit**](../README.md)

***

[typesit](../globals.md) / keysIStockEntryShrinkage

# Variable: keysIStockEntryShrinkage

> `const` **keysIStockEntryShrinkage**: (`"type"` \| `"date"` \| `"id"` \| `"productId"` \| `"delta"` \| `"notes"`)[]

Defined in: [src/ledgers/stock.ts:620](https://github.com/jac4e/typesit/blob/ecabb79981ed0bfd4e8e4bf22e4c8e38a75cd8c2/src/ledgers/stock.ts#L620)

Utility array containing all keys specific to shrinkage stock entries.

This exported constant provides a runtime array of all property keys
that exist on shrinkage stock entries (only base properties, no additional ones).

## Example

```typescript
// Validating shrinkage entry structure
const isValidShrinkageEntry = keysIStockEntryShrinkage.every(key => 
  key in entryObject && entryObject[key] !== undefined
);
```
