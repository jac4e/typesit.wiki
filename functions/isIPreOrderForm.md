[**typesit**](../README.md)

***

[typesit](../globals.md) / isIPreOrderForm

# Function: isIPreOrderForm()

> **isIPreOrderForm**(`input`): `input is IPreOrderForm`

Defined in: [src/ledgers/preorders.ts:199](https://github.com/jac4e/typesit/blob/ecabb79981ed0bfd4e8e4bf22e4c8e38a75cd8c2/src/ledgers/preorders.ts#L199)

Runtime type guard function for validating IPreOrderForm objects.

Validates objects against the IPreOrderForm interface, ensuring all required
fields for creating a new pre-order are present and correctly typed.

 isIPreOrderForm

## Parameters

### input

`unknown`

## Returns

`input is IPreOrderForm`

True if object matches IPreOrderForm interface exactly

## Example

```typescript
// Validating form submission
app.post('/api/preorders', (req, res) => {
  if (isIPreOrderForm(req.body)) {
    const newOrder = await createPreOrder(req.body);
    res.json(newOrder);
  } else {
    res.status(400).json({ error: 'Invalid order form data' });
  }
});
```
