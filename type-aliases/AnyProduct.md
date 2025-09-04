[**typesit**](../README.md)

***

[typesit](../globals.md) / AnyProduct

# Type Alias: AnyProduct

> **AnyProduct** = `ProductBase` & `Partial`\<`ProductTypedProperties`\>

Defined in: [src/product.ts:193](https://github.com/jac4e/typesit/blob/ecabb79981ed0bfd4e8e4bf22e4c8e38a75cd8c2/src/product.ts#L193)

Flexible product type that includes all base properties and optionally any type-specific properties.

This type is used when the product type is unknown or when working with generic products.
It includes all base product properties and makes all type-specific properties optional,
allowing for runtime determination of the actual product type.

## Example

```typescript
// When working with products from API without type information
const processProduct = (product: AnyProduct) => {
  console.log(`Processing: ${product.name}`);
  
  if (product.type === ProductTypes.Stock && product.stock !== undefined) {
    console.log(`Stock level: ${product.stock}`);
  } else if (product.type === ProductTypes.Order && product.order !== undefined) {
    console.log(`Order minimum: ${product.order.minimum}`);
  }
};
```
