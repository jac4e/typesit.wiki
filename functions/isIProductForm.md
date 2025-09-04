[**typesit**](../README.md)

***

[typesit](../globals.md) / isIProductForm

# Function: isIProductForm()

## Call Signature

> **isIProductForm**\<`T`\>(`product`): `product is AnyProductForm`

Defined in: [src/product.ts:500](https://github.com/jac4e/typesit/blob/ecabb79981ed0bfd4e8e4bf22e4c8e38a75cd8c2/src/product.ts#L500)

Type guard to check if an object is a valid IProductForm.

This function provides runtime type checking for product form objects, typically
used when validating form submissions before processing them into full product
objects. It uses typia for validation and supports both generic and type-specific
validation.

### Type Parameters

#### T

`T` *extends* `AnyProductForm` = `AnyProductForm`

The specific product type to check for

### Parameters

#### product

`any`

The object to validate as a product form

### Returns

`product is AnyProductForm`

True if the object is a valid product form of the specified type

### Example

```typescript
// Validating form submission
const handleFormSubmit = (formData: unknown) => {
  if (!isIProductForm(formData)) {
    throw new Error('Invalid product form data');
  }
  // formData is now typed as IProductForm
  return convertFormToProduct(formData);
};

// Type-specific validation
if (isIProductForm(formData, ProductTypes.Stock)) {
  console.log(`Stock form with quantity: ${formData.stock}`);
}
```

## Call Signature

> **isIProductForm**\<`T`\>(`product`, `type`): `product is IProductForm<T>`

Defined in: [src/product.ts:501](https://github.com/jac4e/typesit/blob/ecabb79981ed0bfd4e8e4bf22e4c8e38a75cd8c2/src/product.ts#L501)

Type guard to check if an object is a valid IProductForm.

This function provides runtime type checking for product form objects, typically
used when validating form submissions before processing them into full product
objects. It uses typia for validation and supports both generic and type-specific
validation.

### Type Parameters

#### T

`T` *extends* [`ProductTypes`](../enumerations/ProductTypes.md)

The specific product type to check for

### Parameters

#### product

`any`

The object to validate as a product form

#### type

`T`

Optional specific product type to validate against

### Returns

`product is IProductForm<T>`

True if the object is a valid product form of the specified type

### Example

```typescript
// Validating form submission
const handleFormSubmit = (formData: unknown) => {
  if (!isIProductForm(formData)) {
    throw new Error('Invalid product form data');
  }
  // formData is now typed as IProductForm
  return convertFormToProduct(formData);
};

// Type-specific validation
if (isIProductForm(formData, ProductTypes.Stock)) {
  console.log(`Stock form with quantity: ${formData.stock}`);
}
```
