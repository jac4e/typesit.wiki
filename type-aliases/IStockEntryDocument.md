[**typesit**](../README.md)

***

[typesit](../globals.md) / IStockEntryDocument

# Type Alias: IStockEntryDocument\<T\>

> **IStockEntryDocument**\<`T`\> = `StockEntryDocument`\<`T`\> & `Document`

Defined in: [src/ledgers/stock.ts:383](https://github.com/jac4e/typesit/blob/ecabb79981ed0bfd4e8e4bf22e4c8e38a75cd8c2/src/ledgers/stock.ts#L383)

MongoDB document interface for stock entries with Mongoose integration.

This interface extends the StockEntryDocument type with Mongoose's Document
interface, providing database-specific functionality like save(), remove(),
and other MongoDB operations. It maintains the same conditional typing
pattern for type safety.

## Type Parameters

### T

`T` = `AnyStockEntry`

The stock entry type or AnyStockEntry if not specified

## Example

```typescript
// Working with stock entry documents in database operations
const findPurchaseEntries = async (productId: string): Promise<IStockEntryDocument<StockEntryType.Purchase>[]> => {
  return StockEntryModel.find({ 
    productId, 
    type: StockEntryType.Purchase 
  });
};

const updateEntryCost = async (doc: IStockEntryDocument<StockEntryType.Purchase>, newCost: string) => {
  doc.cost = newCost;
  doc.markModified('cost');
  await doc.save();
};

// Calculating total stock for a product
const calculateStock = async (productId: string): Promise<bigint> => {
  const entries = await StockEntryModel.find({ productId });
  return entries.reduce((total, entry) => {
    return total + BigInt(entry.delta);
  }, 0n);
};
```
