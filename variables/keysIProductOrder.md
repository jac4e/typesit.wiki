[**typesit**](../README.md)

***

[typesit](../globals.md) / keysIProductOrder

# Variable: keysIProductOrder

> `const` **keysIProductOrder**: (`"name"` \| `"type"` \| `"description"` \| `"image"` \| `"id"` \| [`Order`](../enumerations/ProductTypes.md#order) \| `"category"` \| `"price"`)[]

Defined in: [src/product.ts:663](https://github.com/jac4e/typesit/blob/ecabb79981ed0bfd4e8e4bf22e4c8e38a75cd8c2/src/product.ts#L663)

Utility array containing all keys specific to order products.

This exported constant provides a runtime array of all property keys
that exist on order products, including base properties and the order-specific
property.

## Example

```typescript
// Validating order product structure
const isValidOrderProduct = keysIProductOrder.every(key => 
  key in productObject && productObject[key] !== undefined
);
```
