[**typesit**](../README.md)

***

[typesit](../globals.md) / isIStockEntryForm

# Function: isIStockEntryForm()

## Call Signature

> **isIStockEntryForm**\<`T`\>(`entry`): `entry is AnyStockEntryForm`

Defined in: [src/ledgers/stock.ts:485](https://github.com/jac4e/typesit/blob/ecabb79981ed0bfd4e8e4bf22e4c8e38a75cd8c2/src/ledgers/stock.ts#L485)

Type guard to check if an object is a valid IStockEntryForm.

This function provides runtime type checking for stock entry form objects,
typically used when validating form submissions before processing them into
full stock entry objects. It uses typia for validation and supports both
generic and type-specific validation.

### Type Parameters

#### T

`T` *extends* `AnyStockEntryForm` = `AnyStockEntryForm`

The specific stock entry type to check for

### Parameters

#### entry

`any`

The object to validate as a stock entry form

### Returns

`entry is AnyStockEntryForm`

True if the object is a valid stock entry form of the specified type

### Example

```typescript
// Validating form submission
const handleFormSubmit = (formData: unknown) => {
  if (!isIStockEntryForm(formData)) {
    throw new Error('Invalid stock entry form data');
  }
  // formData is now typed as IStockEntryForm
  return convertFormToEntry(formData);
};

// Type-specific form validation
if (isIStockEntryForm(formData, StockEntryType.Purchase)) {
  console.log(`Purchase form with cost: ${formData.cost}`);
}

// Validating API input
const createStockEntry = (input: unknown) => {
  if (!isIStockEntryForm(input, StockEntryType.Sale)) {
    return { error: 'Invalid sale entry format' };
  }
  return processForm(input);
};
```

## Call Signature

> **isIStockEntryForm**\<`T`\>(`entry`, `type`): `entry is IStockEntryForm<T>`

Defined in: [src/ledgers/stock.ts:486](https://github.com/jac4e/typesit/blob/ecabb79981ed0bfd4e8e4bf22e4c8e38a75cd8c2/src/ledgers/stock.ts#L486)

Type guard to check if an object is a valid IStockEntryForm.

This function provides runtime type checking for stock entry form objects,
typically used when validating form submissions before processing them into
full stock entry objects. It uses typia for validation and supports both
generic and type-specific validation.

### Type Parameters

#### T

`T` *extends* [`StockEntryType`](../enumerations/StockEntryType.md)

The specific stock entry type to check for

### Parameters

#### entry

`any`

The object to validate as a stock entry form

#### type

`T`

Optional specific stock entry type to validate against

### Returns

`entry is IStockEntryForm<T>`

True if the object is a valid stock entry form of the specified type

### Example

```typescript
// Validating form submission
const handleFormSubmit = (formData: unknown) => {
  if (!isIStockEntryForm(formData)) {
    throw new Error('Invalid stock entry form data');
  }
  // formData is now typed as IStockEntryForm
  return convertFormToEntry(formData);
};

// Type-specific form validation
if (isIStockEntryForm(formData, StockEntryType.Purchase)) {
  console.log(`Purchase form with cost: ${formData.cost}`);
}

// Validating API input
const createStockEntry = (input: unknown) => {
  if (!isIStockEntryForm(input, StockEntryType.Sale)) {
    return { error: 'Invalid sale entry format' };
  }
  return processForm(input);
};
```
