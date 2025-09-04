[**typesit**](../README.md)

***

[typesit](../globals.md) / keysIProductStock

# Variable: keysIProductStock

> `const` **keysIProductStock**: (`"name"` \| `"type"` \| `"description"` \| `"image"` \| `"id"` \| [`Stock`](../enumerations/ProductTypes.md#stock) \| `"category"` \| `"price"`)[]

Defined in: [src/product.ts:646](https://github.com/jac4e/typesit/blob/ecabb79981ed0bfd4e8e4bf22e4c8e38a75cd8c2/src/product.ts#L646)

Utility array containing all keys specific to stock products.

This exported constant provides a runtime array of all property keys
that exist on stock products, including base properties and the stock-specific
property.

## Example

```typescript
// Extracting only stock product properties
const stockData = keysIProductStock.reduce((acc, key) => {
  if (key in sourceObject) acc[key] = sourceObject[key];
  return acc;
}, {});
```
