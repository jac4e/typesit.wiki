[**typesit**](../README.md)

***

[typesit](../globals.md) / isIProductDocument

# Function: isIProductDocument()

## Call Signature

> **isIProductDocument**\<`T`\>(`product`): `product is IProductDocument<AnyProductDocument>`

Defined in: [src/product.ts:573](https://github.com/jac4e/typesit/blob/ecabb79981ed0bfd4e8e4bf22e4c8e38a75cd8c2/src/product.ts#L573)

Type guard to check if an object is a valid IProductDocument.

This function provides runtime type checking for product document objects
as they would exist in the database. It's primarily used in backend code
when working with MongoDB documents and ensuring data integrity.

Note: This type guard cannot be fully tested in isolation as it requires
a MongoDB schema and model, which exist in the backend codebase.

### Type Parameters

#### T

`T` *extends* `AnyProductDocument` = `AnyProductDocument`

The specific product type to check for

### Parameters

#### product

`any`

The object to validate as a product document

### Returns

`product is IProductDocument<AnyProductDocument>`

True if the object is a valid product document of the specified type

### Example

```typescript
// Validating database query results
const findAndValidateProduct = async (id: string) => {
  const doc = await ProductModel.findById(id);
  if (!isIProductDocument(doc)) {
    throw new Error('Invalid product document from database');
  }
  return doc;
};

// Type-specific validation in database operations
const updateStockProduct = async (doc: unknown, newStock: string) => {
  if (!isIProductDocument(doc, ProductTypes.Stock)) {
    throw new Error('Document is not a stock product');
  }
  doc.stock = newStock;
  await doc.save();
};
```

## Call Signature

> **isIProductDocument**\<`T`\>(`product`, `type`): `product is IProductDocument<T>`

Defined in: [src/product.ts:574](https://github.com/jac4e/typesit/blob/ecabb79981ed0bfd4e8e4bf22e4c8e38a75cd8c2/src/product.ts#L574)

Type guard to check if an object is a valid IProductDocument.

This function provides runtime type checking for product document objects
as they would exist in the database. It's primarily used in backend code
when working with MongoDB documents and ensuring data integrity.

Note: This type guard cannot be fully tested in isolation as it requires
a MongoDB schema and model, which exist in the backend codebase.

### Type Parameters

#### T

`T` *extends* [`ProductTypes`](../enumerations/ProductTypes.md)

The specific product type to check for

### Parameters

#### product

`any`

The object to validate as a product document

#### type

`T`

Optional specific product type to validate against

### Returns

`product is IProductDocument<T>`

True if the object is a valid product document of the specified type

### Example

```typescript
// Validating database query results
const findAndValidateProduct = async (id: string) => {
  const doc = await ProductModel.findById(id);
  if (!isIProductDocument(doc)) {
    throw new Error('Invalid product document from database');
  }
  return doc;
};

// Type-specific validation in database operations
const updateStockProduct = async (doc: unknown, newStock: string) => {
  if (!isIProductDocument(doc, ProductTypes.Stock)) {
    throw new Error('Document is not a stock product');
  }
  doc.stock = newStock;
  await doc.save();
};
```
