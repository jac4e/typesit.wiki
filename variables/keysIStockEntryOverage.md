[**typesit**](../README.md)

***

[typesit](../globals.md) / keysIStockEntryOverage

# Variable: keysIStockEntryOverage

> `const` **keysIStockEntryOverage**: (`"type"` \| `"date"` \| `"id"` \| `"productId"` \| `"delta"` \| `"notes"`)[]

Defined in: [src/ledgers/stock.ts:640](https://github.com/jac4e/typesit/blob/ecabb79981ed0bfd4e8e4bf22e4c8e38a75cd8c2/src/ledgers/stock.ts#L640)

Utility array containing all keys specific to overage stock entries.

This exported constant provides a runtime array of all property keys
that exist on overage stock entries (only base properties, no additional ones).

## Example

```typescript
// Creating overage entry from partial data
const createOverageEntry = (data: Partial<IStockEntry>) => {
  const entry = {} as IStockEntry<StockEntryType.Overage>;
  keysIStockEntryOverage.forEach(key => {
    if (key in data) entry[key] = data[key];
  });
  return entry;
};
```
