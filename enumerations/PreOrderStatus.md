[**typesit**](../README.md)

***

[typesit](../globals.md) / PreOrderStatus

# Enumeration: PreOrderStatus

Defined in: [src/ledgers/preorders.ts:44](https://github.com/jac4e/typesit/blob/ecabb79981ed0bfd4e8e4bf22e4c8e38a75cd8c2/src/ledgers/preorders.ts#L44)

Enumeration of all possible pre-order status values.
Represents the lifecycle stages of a pre-order from initial placement to final resolution.

## Example

```typescript
// Creating a new pre-order
const newPreOrder: IPreOrder = {
  // ...other properties
  status: PreOrderStatus.Ordered
};

// Checking order status
if (preOrder.status === PreOrderStatus.Fulfilled) {
  console.log('Order has been completed and shipped');
}
```

## Enumeration Members

### Cancelled

> **Cancelled**: `"cancelled"`

Defined in: [src/ledgers/preorders.ts:52](https://github.com/jac4e/typesit/blob/ecabb79981ed0bfd4e8e4bf22e4c8e38a75cd8c2/src/ledgers/preorders.ts#L52)

Order was cancelled by customer or system

***

### Fulfilled

> **Fulfilled**: `"fulfilled"`

Defined in: [src/ledgers/preorders.ts:49](https://github.com/jac4e/typesit/blob/ecabb79981ed0bfd4e8e4bf22e4c8e38a75cd8c2/src/ledgers/preorders.ts#L49)

Order has been fulfilled and shipped to customer

***

### Ordered

> **Ordered**: `"ordered"`

Defined in: [src/ledgers/preorders.ts:46](https://github.com/jac4e/typesit/blob/ecabb79981ed0bfd4e8e4bf22e4c8e38a75cd8c2/src/ledgers/preorders.ts#L46)

Initial status when customer places a pre-order

***

### Unordered

> **Unordered**: `"unordered"`

Defined in: [src/ledgers/preorders.ts:55](https://github.com/jac4e/typesit/blob/ecabb79981ed0bfd4e8e4bf22e4c8e38a75cd8c2/src/ledgers/preorders.ts#L55)

Order was removed or never placed (placeholder status)
