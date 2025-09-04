[**typesit**](../README.md)

***

[typesit](../globals.md) / isIPreOrder

# Function: isIPreOrder()

> **isIPreOrder**(`input`): `input is IPreOrder`

Defined in: [src/ledgers/preorders.ts:174](https://github.com/jac4e/typesit/blob/ecabb79981ed0bfd4e8e4bf22e4c8e38a75cd8c2/src/ledgers/preorders.ts#L174)

Runtime type guard function for validating IPreOrder objects.

Uses typia to perform compile-time optimized runtime validation of objects
against the IPreOrder interface. This ensures type safety when processing
data from external sources like APIs or user input.

 isIPreOrder

## Parameters

### input

`unknown`

## Returns

`input is IPreOrder`

True if object matches IPreOrder interface exactly

## Example

```typescript
// Validating API response data
const apiData = await fetchPreOrder(orderId);

if (isIPreOrder(apiData)) {
  // TypeScript now knows apiData is IPreOrder
  console.log(`Order ${apiData.id} for ${apiData.amount} items`);
  processOrder(apiData);
} else {
  console.error('Invalid pre-order data received');
}
```
