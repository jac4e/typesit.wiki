[**typesit**](../README.md)

***

[typesit](../globals.md) / IPreOrderForm

# Type Alias: IPreOrderForm

> **IPreOrderForm** = `Omit`\<[`IPreOrder`](../interfaces/IPreOrder.md), `"id"` \| `"date"` \| `"lastUpdated"`\>

Defined in: [src/ledgers/preorders.ts:137](https://github.com/jac4e/typesit/blob/ecabb79981ed0bfd4e8e4bf22e4c8e38a75cd8c2/src/ledgers/preorders.ts#L137)

Form interface for creating new pre-orders.

This type omits system-generated fields (id, date, lastUpdated) from the full
IPreOrder interface, leaving only the fields that users need to provide when
creating a new pre-order. Used in forms and API endpoints for order creation.

## Example

```typescript
// Creating a new pre-order form
const orderForm: IPreOrderForm = {
  accountId: 'acc_user123',
  productId: 'prod_tshirt_xl',
  amount: 5n, // Pre-ordering 5 t-shirts
  status: PreOrderStatus.Ordered
};

// Form would be processed to create full IPreOrder with generated fields
const fullOrder: IPreOrder = {
  ...orderForm,
  id: generateId(),
  date: new Date(),
  lastUpdated: new Date()
};
```
