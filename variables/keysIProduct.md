[**typesit**](../README.md)

***

[typesit](../globals.md) / keysIProduct

# Variable: keysIProduct

> `const` **keysIProduct**: (keyof ProductTypedProperties \| keyof ProductBase)[]

Defined in: [src/product.ts:628](https://github.com/jac4e/typesit/blob/ecabb79981ed0bfd4e8e4bf22e4c8e38a75cd8c2/src/product.ts#L628)

Utility array containing all keys of the IProduct interface.

This exported constant provides a runtime array of all property keys
that exist on the IProduct interface, useful for dynamic property
access, validation, or iteration.

## Example

```typescript
// Iterating over all product properties
keysIProduct.forEach(key => {
  console.log(`Product has property: ${key}`);
});

// Validating object has all required keys
const hasAllKeys = keysIProduct.every(key => key in productObject);
```
