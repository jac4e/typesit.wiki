[**typesit**](../README.md)

***

[typesit](../globals.md) / StockEntryType

# Enumeration: StockEntryType

Defined in: [src/ledgers/stock.ts:82](https://github.com/jac4e/typesit/blob/ecabb79981ed0bfd4e8e4bf22e4c8e38a75cd8c2/src/ledgers/stock.ts#L82)

Enumeration of all possible stock entry types.

This enum defines the different reasons why stock levels might change,
each with specific business logic and required properties. The enum values
are used as discriminator properties in the type system to ensure type safety.

## Example

```typescript
// Using enum values for type discrimination
const createStockEntry = (type: StockEntryType, data: any) => {
  switch (type) {
    case StockEntryType.Purchase:
      // TypeScript knows 'cost' property is required
      return { ...data, cost: data.cost };
    case StockEntryType.Sale:
      // No additional properties required
      return data;
    // ... other cases
  }
};

// Type-safe entry creation
const entry = createStockEntry(StockEntryType.Purchase, {
  delta: 100n,
  cost: 500n // Required for purchases
});
```

## Enumeration Members

### Overage

> **Overage**: `"overage"`

Defined in: [src/ledgers/stock.ts:88](https://github.com/jac4e/typesit/blob/ecabb79981ed0bfd4e8e4bf22e4c8e38a75cd8c2/src/ledgers/stock.ts#L88)

Stock increase due to miscount corrections or found inventory

***

### Purchase

> **Purchase**: `"purchase"`

Defined in: [src/ledgers/stock.ts:84](https://github.com/jac4e/typesit/blob/ecabb79981ed0bfd4e8e4bf22e4c8e38a75cd8c2/src/ledgers/stock.ts#L84)

Stock increase due to purchasing from suppliers - requires cost information

***

### Sale

> **Sale**: `"sale"`

Defined in: [src/ledgers/stock.ts:90](https://github.com/jac4e/typesit/blob/ecabb79981ed0bfd4e8e4bf22e4c8e38a75cd8c2/src/ledgers/stock.ts#L90)

Stock decrease due to customer sales

***

### Shrinkage

> **Shrinkage**: `"shrinkage"`

Defined in: [src/ledgers/stock.ts:86](https://github.com/jac4e/typesit/blob/ecabb79981ed0bfd4e8e4bf22e4c8e38a75cd8c2/src/ledgers/stock.ts#L86)

Stock decrease due to theft, damage, spoilage, or other losses
