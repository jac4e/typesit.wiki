[**typesit**](../README.md)

***

[typesit](../globals.md) / isIStockEntry

# Function: isIStockEntry()

## Call Signature

> **isIStockEntry**\<`T`\>(`entry`): `entry is AnyStockEntry`

Defined in: [src/ledgers/stock.ts:423](https://github.com/jac4e/typesit/blob/ecabb79981ed0bfd4e8e4bf22e4c8e38a75cd8c2/src/ledgers/stock.ts#L423)

Type guard to check if an object is a valid IStockEntry.

This function provides runtime type checking for stock entry objects using typia
for validation. It can be used in two ways: with or without a specific type
parameter to narrow down to a specific stock entry type.

### Type Parameters

#### T

`T` *extends* `AnyStockEntry` = `AnyStockEntry`

The specific stock entry type to check for

### Parameters

#### entry

`any`

The object to validate

### Returns

`entry is AnyStockEntry`

True if the object is a valid stock entry of the specified type

### Example

```typescript
// Generic stock entry validation
if (isIStockEntry(data)) {
  console.log(`Valid entry: ${data.id}`);
}

// Type-specific validation
if (isIStockEntry(data, StockEntryType.Purchase)) {
  console.log(`Purchase cost: ${data.cost}`); // Type-safe access to cost
}

// Using in API endpoint validation
const processStockEntry = (input: unknown) => {
  if (!isIStockEntry(input)) {
    throw new Error('Invalid stock entry data');
  }
  // input is now typed as IStockEntry
  return processEntry(input);
};
```

## Call Signature

> **isIStockEntry**\<`T`\>(`entry`, `type`): `entry is IStockEntry<T>`

Defined in: [src/ledgers/stock.ts:424](https://github.com/jac4e/typesit/blob/ecabb79981ed0bfd4e8e4bf22e4c8e38a75cd8c2/src/ledgers/stock.ts#L424)

Type guard to check if an object is a valid IStockEntry.

This function provides runtime type checking for stock entry objects using typia
for validation. It can be used in two ways: with or without a specific type
parameter to narrow down to a specific stock entry type.

### Type Parameters

#### T

`T` *extends* [`StockEntryType`](../enumerations/StockEntryType.md)

The specific stock entry type to check for

### Parameters

#### entry

`any`

The object to validate

#### type

`T`

Optional specific stock entry type to validate against

### Returns

`entry is IStockEntry<T>`

True if the object is a valid stock entry of the specified type

### Example

```typescript
// Generic stock entry validation
if (isIStockEntry(data)) {
  console.log(`Valid entry: ${data.id}`);
}

// Type-specific validation
if (isIStockEntry(data, StockEntryType.Purchase)) {
  console.log(`Purchase cost: ${data.cost}`); // Type-safe access to cost
}

// Using in API endpoint validation
const processStockEntry = (input: unknown) => {
  if (!isIStockEntry(input)) {
    throw new Error('Invalid stock entry data');
  }
  // input is now typed as IStockEntry
  return processEntry(input);
};
```
