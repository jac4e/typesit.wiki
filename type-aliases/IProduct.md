[**typesit**](../README.md)

***

[typesit](../globals.md) / IProduct

# Type Alias: IProduct\<T\>

> **IProduct**\<`T`\> = `T` *extends* [`ProductTypes`](../enumerations/ProductTypes.md) ? `Omit`\<`ProductBase`, `"type"`\> & `object` & `{ [key in T]: ProductTypedProperties[T] }` : [`AnyProduct`](AnyProduct.md)

Defined in: [src/product.ts:240](https://github.com/jac4e/typesit/blob/ecabb79981ed0bfd4e8e4bf22e4c8e38a75cd8c2/src/product.ts#L240)

Main product interface with conditional typing based on product type.

This is the primary interface for working with products in the system. It uses
TypeScript's conditional types to ensure that the correct properties are available
based on the product type specified. When no type is specified, it defaults to
AnyProduct allowing for flexible usage.

## Type Parameters

### T

`T` = [`AnyProduct`](AnyProduct.md)

The product type or AnyProduct if not specified

## Example

```typescript
// Type-specific product (preferred for type safety)
const stockProduct: IProduct<ProductTypes.Stock> = {
  id: 'prod_123',
  category: ProductCategories.Food,
  name: 'Energy Bar',
  price: 250n, // $2.50
  type: ProductTypes.Stock,
  stock: 100n // Must have stock property
};

const orderProduct: IProduct<ProductTypes.Order> = {
  id: 'prod_456',
  category: ProductCategories.Clothing,
  name: 'Custom T-Shirt',
  price: 2000n, // $20.00
  type: ProductTypes.Order,
  order: { // Must have order property
    supplier: 'Clothing Co',
    minimum: 25n,
    current: 15n
  }
};

// Generic product (when type is unknown)
const anyProduct: IProduct = {
  id: 'prod_789',
  category: ProductCategories.Other,
  name: 'Mystery Item',
  price: 1000n,
  type: ProductTypes.Stock
  // Additional properties depend on actual type
};
```
