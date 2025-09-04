[**typesit**](../README.md)

***

[typesit](../globals.md) / IStockEntry

# Type Alias: IStockEntry\<T\>

> **IStockEntry**\<`T`\> = `T` *extends* [`StockEntryType`](../enumerations/StockEntryType.md) ? `Omit`\<`StockEntryBase`, `"type"`\> & `object` & `StockTypedProperties`\[`T`\] : `AnyStockEntry`

Defined in: [src/ledgers/stock.ts:209](https://github.com/jac4e/typesit/blob/ecabb79981ed0bfd4e8e4bf22e4c8e38a75cd8c2/src/ledgers/stock.ts#L209)

Main stock entry interface with conditional typing based on entry type.

This is the primary interface for working with stock entries in the system. It uses
TypeScript's conditional types to ensure that the correct properties are available
based on the stock entry type specified. When no type is specified, it defaults to
AnyStockEntry allowing for flexible usage.

## Type Parameters

### T

`T` = `AnyStockEntry`

The stock entry type or AnyStockEntry if not specified

## Example

```typescript
// Type-specific stock entries (preferred for type safety)
const purchase: IStockEntry<StockEntryType.Purchase> = {
  id: 'entry_123',
  date: new Date(),
  productId: 'prod_456',
  type: StockEntryType.Purchase,
  delta: 100n, // Adding 100 units
  cost: 250n, // $2.50 per unit (required for purchases)
  notes: 'Weekly supplier delivery'
};

const sale: IStockEntry<StockEntryType.Sale> = {
  id: 'entry_124',
  date: new Date(),
  productId: 'prod_456',
  type: StockEntryType.Sale,
  delta: -10n, // Removing 10 units
  notes: 'Customer purchase'
  // No cost property needed for sales
};

// Generic entry (when type is unknown)
const anyEntry: IStockEntry = {
  id: 'entry_125',
  date: new Date(),
  productId: 'prod_789',
  type: StockEntryType.Shrinkage,
  delta: -5n
  // Additional properties depend on actual type
};
```
