[**typesit**](../README.md)

***

[typesit](../globals.md) / isIProduct

# Function: isIProduct()

## Call Signature

> **isIProduct**\<`T`\>(`product`): `product is AnyProduct`

Defined in: [src/product.ts:435](https://github.com/jac4e/typesit/blob/ecabb79981ed0bfd4e8e4bf22e4c8e38a75cd8c2/src/product.ts#L435)

Type guard to check if an object is a valid IProduct.

This function provides runtime type checking for product objects using typia
for validation. It can be used in two ways: with or without a specific type
parameter to narrow down to a specific product type.

### Type Parameters

#### T

`T` *extends* [`AnyProduct`](../type-aliases/AnyProduct.md) = [`AnyProduct`](../type-aliases/AnyProduct.md)

The specific product type to check for

### Parameters

#### product

`any`

The object to validate

### Returns

`product is AnyProduct`

True if the object is a valid product of the specified type

### Example

```typescript
// Generic product validation
if (isIProduct(data)) {
  console.log(`Valid product: ${data.name}`);
}

// Type-specific validation
if (isIProduct(data, ProductTypes.Stock)) {
  console.log(`Stock level: ${data.stock}`); // Type-safe access to stock
}

// Using in function parameters
const processProduct = (input: unknown) => {
  if (!isIProduct(input)) {
    throw new Error('Invalid product data');
  }
  // input is now typed as IProduct
  return input.name;
};
```

## Call Signature

> **isIProduct**\<`T`\>(`product`, `type`): `product is IProduct<T>`

Defined in: [src/product.ts:436](https://github.com/jac4e/typesit/blob/ecabb79981ed0bfd4e8e4bf22e4c8e38a75cd8c2/src/product.ts#L436)

Type guard to check if an object is a valid IProduct.

This function provides runtime type checking for product objects using typia
for validation. It can be used in two ways: with or without a specific type
parameter to narrow down to a specific product type.

### Type Parameters

#### T

`T` *extends* [`ProductTypes`](../enumerations/ProductTypes.md)

The specific product type to check for

### Parameters

#### product

`any`

The object to validate

#### type

`T`

Optional specific product type to validate against

### Returns

`product is IProduct<T>`

True if the object is a valid product of the specified type

### Example

```typescript
// Generic product validation
if (isIProduct(data)) {
  console.log(`Valid product: ${data.name}`);
}

// Type-specific validation
if (isIProduct(data, ProductTypes.Stock)) {
  console.log(`Stock level: ${data.stock}`); // Type-safe access to stock
}

// Using in function parameters
const processProduct = (input: unknown) => {
  if (!isIProduct(input)) {
    throw new Error('Invalid product data');
  }
  // input is now typed as IProduct
  return input.name;
};
```
