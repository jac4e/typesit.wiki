[**typesit**](../README.md)

***

[typesit](../globals.md) / keysIStockEntrySale

# Variable: keysIStockEntrySale

> `const` **keysIStockEntrySale**: (`"type"` \| `"date"` \| `"id"` \| `"productId"` \| `"delta"` \| `"notes"`)[]

Defined in: [src/ledgers/stock.ts:659](https://github.com/jac4e/typesit/blob/ecabb79981ed0bfd4e8e4bf22e4c8e38a75cd8c2/src/ledgers/stock.ts#L659)

Utility array containing all keys specific to sale stock entries.

This exported constant provides a runtime array of all property keys
that exist on sale stock entries (only base properties, no additional ones).

## Example

```typescript
// Filtering sale-specific properties from mixed data
const extractSaleProperties = (mixedData: Record<string, any>) => {
  return keysIStockEntrySale.reduce((acc, key) => {
    if (key in mixedData) acc[key] = mixedData[key];
    return acc;
  }, {} as Partial<IStockEntry<StockEntryType.Sale>>);
};
```
