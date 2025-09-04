[**typesit**](../README.md)

***

[typesit](../globals.md) / IProductDocument

# Type Alias: IProductDocument\<T\>

> **IProductDocument**\<`T`\> = `ProductDocument`\<`T`\> & `Document`

Defined in: [src/product.ts:390](https://github.com/jac4e/typesit/blob/ecabb79981ed0bfd4e8e4bf22e4c8e38a75cd8c2/src/product.ts#L390)

MongoDB document interface for products with Mongoose integration.

This interface extends the ProductDocument type with Mongoose's Document
interface, providing database-specific functionality like save(), remove(),
and other MongoDB operations. It maintains the same conditional typing
pattern for type safety.

## Type Parameters

### T

`T` = [`AnyProduct`](AnyProduct.md)

The product type or AnyProductDocument if not specified

## Example

```typescript
// Working with product documents in database operations
const findStockProduct = async (id: string): Promise<IProductDocument<ProductTypes.Stock> | null> => {
  return ProductModel.findOne({ _id: id, type: ProductTypes.Stock });
};

const updateStock = async (doc: IProductDocument<ProductTypes.Stock>, newStock: bigint) => {
  doc.stock = newStock;
  doc.updatedAt = new Date();
  await doc.save();
};
```
