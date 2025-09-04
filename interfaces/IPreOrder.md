[**typesit**](../README.md)

***

[typesit](../globals.md) / IPreOrder

# Interface: IPreOrder

Defined in: [src/ledgers/preorders.ts:86](https://github.com/jac4e/typesit/blob/ecabb79981ed0bfd4e8e4bf22e4c8e38a75cd8c2/src/ledgers/preorders.ts#L86)

Complete pre-order record interface containing all tracking information.

This interface represents a full pre-order entry in the system, including
timestamps, customer information, product details, and order status. Pre-orders
allow customers to reserve products that require minimum order quantities from
suppliers before they can be fulfilled.

 IPreOrder

## Example

```typescript
const preOrder: IPreOrder = {
  date: new Date('2023-06-01'),
  lastUpdated: new Date('2023-06-02'),
  id: 'preorder_12345',
  accountId: 'acc_67890',
  productId: 'prod_abc123',
  amount: 25n, // 25 items
  status: PreOrderStatus.Ordered
};

// Checking if order meets minimum quantity
if (preOrder.amount >= product.order.minimum) {
  console.log('Order can be processed');
}
```

## Properties

### accountId

> **accountId**: `string`

Defined in: [src/ledgers/preorders.ts:97](https://github.com/jac4e/typesit/blob/ecabb79981ed0bfd4e8e4bf22e4c8e38a75cd8c2/src/ledgers/preorders.ts#L97)

ID of the customer account that placed this pre-order

***

### amount

> **amount**: `bigint`

Defined in: [src/ledgers/preorders.ts:103](https://github.com/jac4e/typesit/blob/ecabb79981ed0bfd4e8e4bf22e4c8e38a75cd8c2/src/ledgers/preorders.ts#L103)

Quantity of items being pre-ordered (in smallest unit)

***

### date

> **date**: `string` \| `Date`

Defined in: [src/ledgers/preorders.ts:88](https://github.com/jac4e/typesit/blob/ecabb79981ed0bfd4e8e4bf22e4c8e38a75cd8c2/src/ledgers/preorders.ts#L88)

Date when the pre-order was initially created

***

### id

> **id**: `string`

Defined in: [src/ledgers/preorders.ts:94](https://github.com/jac4e/typesit/blob/ecabb79981ed0bfd4e8e4bf22e4c8e38a75cd8c2/src/ledgers/preorders.ts#L94)

Unique identifier for this pre-order

***

### lastUpdated

> **lastUpdated**: `string` \| `Date`

Defined in: [src/ledgers/preorders.ts:91](https://github.com/jac4e/typesit/blob/ecabb79981ed0bfd4e8e4bf22e4c8e38a75cd8c2/src/ledgers/preorders.ts#L91)

Date when the pre-order was last modified

***

### productId

> **productId**: `string`

Defined in: [src/ledgers/preorders.ts:100](https://github.com/jac4e/typesit/blob/ecabb79981ed0bfd4e8e4bf22e4c8e38a75cd8c2/src/ledgers/preorders.ts#L100)

ID of the product being pre-ordered

***

### status

> **status**: [`PreOrderStatus`](../enumerations/PreOrderStatus.md)

Defined in: [src/ledgers/preorders.ts:106](https://github.com/jac4e/typesit/blob/ecabb79981ed0bfd4e8e4bf22e4c8e38a75cd8c2/src/ledgers/preorders.ts#L106)

Current status of the pre-order in its lifecycle
