[**typesit**](../README.md)

***

[typesit](../globals.md) / keysIStockEntryPurchase

# Variable: keysIStockEntryPurchase

> `const` **keysIStockEntryPurchase**: (`"type"` \| `"date"` \| `"id"` \| `"productId"` \| `"delta"` \| `"notes"` \| `"cost"`)[]

Defined in: [src/ledgers/stock.ts:604](https://github.com/jac4e/typesit/blob/ecabb79981ed0bfd4e8e4bf22e4c8e38a75cd8c2/src/ledgers/stock.ts#L604)

Utility array containing all keys specific to purchase stock entries.

This exported constant provides a runtime array of all property keys
that exist on purchase stock entries, including base properties and the
purchase-specific cost property.

## Example

```typescript
// Extracting only purchase entry properties
const purchaseData = keysIStockEntryPurchase.reduce((acc, key) => {
  if (key in sourceObject) acc[key] = sourceObject[key];
  return acc;
}, {});
```
