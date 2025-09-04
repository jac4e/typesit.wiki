[**typesit**](../README.md)

***

[typesit](../globals.md) / isIStockEntryDocument

# Function: isIStockEntryDocument()

## Call Signature

> **isIStockEntryDocument**\<`T`\>(`entry`): `entry is IStockEntryDocument<AnyStockEntryDocument>`

Defined in: [src/ledgers/stock.ts:546](https://github.com/jac4e/typesit/blob/ecabb79981ed0bfd4e8e4bf22e4c8e38a75cd8c2/src/ledgers/stock.ts#L546)

Type guard to check if an object is a valid IStockEntryDocument.

This function provides runtime type checking for stock entry document objects
as they would exist in the database. It's primarily used in backend code
when working with MongoDB documents and ensuring data integrity.

### Type Parameters

#### T

`T` *extends* `AnyStockEntryDocument` = `AnyStockEntryDocument`

The specific stock entry type to check for

### Parameters

#### entry

`any`

The object to validate as a stock entry document

### Returns

`entry is IStockEntryDocument<AnyStockEntryDocument>`

True if the object is a valid stock entry document of the specified type

### Example

```typescript
// Validating database query results
const findAndValidateEntry = async (id: string) => {
  const doc = await StockEntryModel.findById(id);
  if (!isIStockEntryDocument(doc)) {
    throw new Error('Invalid stock entry document from database');
  }
  return doc;
};

// Type-specific validation in database operations
const aggregatePurchaseCosts = async (productId: string) => {
  const docs = await StockEntryModel.find({ productId });
  return docs
    .filter(doc => isIStockEntryDocument(doc, StockEntryType.Purchase))
    .reduce((total, doc) => total + parseFloat(doc.cost), 0);
};

// Pipeline validation
const processDatabaseResults = (docs: unknown[]) => {
  return docs
    .filter(isIStockEntryDocument)
    .map(doc => convertDocumentToEntry(doc));
};
```

## Call Signature

> **isIStockEntryDocument**\<`T`\>(`entry`, `type`): `entry is IStockEntryDocument<T>`

Defined in: [src/ledgers/stock.ts:547](https://github.com/jac4e/typesit/blob/ecabb79981ed0bfd4e8e4bf22e4c8e38a75cd8c2/src/ledgers/stock.ts#L547)

Type guard to check if an object is a valid IStockEntryDocument.

This function provides runtime type checking for stock entry document objects
as they would exist in the database. It's primarily used in backend code
when working with MongoDB documents and ensuring data integrity.

### Type Parameters

#### T

`T` *extends* [`StockEntryType`](../enumerations/StockEntryType.md)

The specific stock entry type to check for

### Parameters

#### entry

`any`

The object to validate as a stock entry document

#### type

`T`

Optional specific stock entry type to validate against

### Returns

`entry is IStockEntryDocument<T>`

True if the object is a valid stock entry document of the specified type

### Example

```typescript
// Validating database query results
const findAndValidateEntry = async (id: string) => {
  const doc = await StockEntryModel.findById(id);
  if (!isIStockEntryDocument(doc)) {
    throw new Error('Invalid stock entry document from database');
  }
  return doc;
};

// Type-specific validation in database operations
const aggregatePurchaseCosts = async (productId: string) => {
  const docs = await StockEntryModel.find({ productId });
  return docs
    .filter(doc => isIStockEntryDocument(doc, StockEntryType.Purchase))
    .reduce((total, doc) => total + parseFloat(doc.cost), 0);
};

// Pipeline validation
const processDatabaseResults = (docs: unknown[]) => {
  return docs
    .filter(isIStockEntryDocument)
    .map(doc => convertDocumentToEntry(doc));
};
```
