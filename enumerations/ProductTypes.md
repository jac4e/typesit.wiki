[**typesit**](../README.md)

***

[typesit](../globals.md) / ProductTypes

# Enumeration: ProductTypes

Defined in: [src/product.ts:93](https://github.com/jac4e/typesit/blob/ecabb79981ed0bfd4e8e4bf22e4c8e38a75cd8c2/src/product.ts#L93)

Enumeration defining the two fundamental product management strategies.

This enum determines how a product is handled in the inventory and ordering system.
The choice affects which additional properties are required and how the product
lifecycle is managed.

## Example

```typescript
// Stock product - kept in inventory
const energyDrink: IProduct<ProductTypes.Stock> = {
  type: ProductTypes.Stock,
  stock: 150n, // 150 units in stock
  // ...other properties
};

// Order product - ordered from supplier
const customTShirt: IProduct<ProductTypes.Order> = {
  type: ProductTypes.Order,
  order: {
    supplier: 'T-Shirt Co',
    minimum: 25n, // Minimum order of 25 shirts
    current: 12n  // 12 pre-orders so far
  },
  // ...other properties
};
```

## Enumeration Members

### Order

> **Order**: `"order"`

Defined in: [src/product.ts:98](https://github.com/jac4e/typesit/blob/ecabb79981ed0bfd4e8e4bf22e4c8e38a75cd8c2/src/product.ts#L98)

Products ordered from suppliers when minimum quantities are reached

***

### Stock

> **Stock**: `"stock"`

Defined in: [src/product.ts:95](https://github.com/jac4e/typesit/blob/ecabb79981ed0bfd4e8e4bf22e4c8e38a75cd8c2/src/product.ts#L95)

Products kept in physical inventory for immediate sale
