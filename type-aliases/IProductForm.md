[**typesit**](../README.md)

***

[typesit](../globals.md) / IProductForm

# Type Alias: IProductForm\<T\>

> **IProductForm**\<`T`\> = `T` *extends* [`ProductTypes`](../enumerations/ProductTypes.md) ? `Omit`\<`ProductBaseForm`, `"type"`\> & `object` & `{ [key in T]: ProductTypedPropertiesForm[T] }` : `AnyProductForm`

Defined in: [src/product.ts:292](https://github.com/jac4e/typesit/blob/ecabb79981ed0bfd4e8e4bf22e4c8e38a75cd8c2/src/product.ts#L292)

Form data interface for creating or editing products with conditional typing.

This interface represents product data as it would be submitted from a form,
before validation and processing. It uses the same conditional typing pattern
as IProduct but with form-specific property types (e.g., strings instead of
bigints for numeric values).

## Type Parameters

### T

`T` = [`AnyProduct`](AnyProduct.md)

The product type or AnyProductForm if not specified

## Example

```typescript
// Creating a stock product from form data
const stockForm: IProductForm<ProductTypes.Stock> = {
  id: 'prod_123',
  category: 'Food',
  name: 'Energy Bar',
  price: '2.50', // String representation
  type: ProductTypes.Stock,
  stock: '100' // String representation
};

// Processing form data
const processForm = (form: IProductForm) => {
  const product: IProduct = {
    ...form,
    price: BigInt(Math.round(parseFloat(form.price) * 100)),
    category: form.category as ProductCategories,
    // Additional type-specific processing...
  };
};
```
