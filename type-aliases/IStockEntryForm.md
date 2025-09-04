[**typesit**](../README.md)

***

[typesit](../globals.md) / IStockEntryForm

# Type Alias: IStockEntryForm\<T\>

> **IStockEntryForm**\<`T`\> = `T` *extends* [`StockEntryType`](../enumerations/StockEntryType.md) ? `Omit`\<`StockEntryBaseForm`, `"type"`\> & `object` & `StockTypedPropertiesForm`\[`T`\] : `AnyStockEntryForm`

Defined in: [src/ledgers/stock.ts:283](https://github.com/jac4e/typesit/blob/ecabb79981ed0bfd4e8e4bf22e4c8e38a75cd8c2/src/ledgers/stock.ts#L283)

Form data interface for creating stock entries with conditional typing.

This interface represents stock entry data as it would be submitted from a form,
before validation and processing. It uses the same conditional typing pattern
as IStockEntry but excludes auto-generated fields like id and date.

## Type Parameters

### T

`T` = `AnyStockEntryForm`

The stock entry type or AnyStockEntryForm if not specified

## Example

```typescript
// Creating a purchase entry from form data
const purchaseForm: IStockEntryForm<StockEntryType.Purchase> = {
  productId: 'prod_123',
  type: StockEntryType.Purchase,
  delta: 50n,
  cost: 300n, // Required for purchases
  notes: 'Monthly restock'
};

// Processing form data
const processForm = (form: IStockEntryForm) => {
  const entry: IStockEntry = {
    ...form,
    id: generateId(),
    date: new Date()
  };
  return saveEntry(entry);
};

// Type-safe form validation
const validatePurchaseForm = (form: unknown): form is IStockEntryForm<StockEntryType.Purchase> => {
  return isIStockEntryForm(form, StockEntryType.Purchase);
};
```
