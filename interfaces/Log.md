[**typesit**](../README.md)

***

[typesit](../globals.md) / Log

# Interface: Log

Defined in: [src/log.ts:44](https://github.com/jac4e/typesit/blob/ecabb79981ed0bfd4e8e4bf22e4c8e38a75cd8c2/src/log.ts#L44)

Represents a structured log entry for system events and user actions.

The Log interface provides a flexible structure for capturing various types of
events with arbitrary data payloads. This enables comprehensive logging for
debugging, auditing, and system monitoring purposes.

## Example

```typescript
const userActionLog: Log = {
  id: 'log_user_purchase_001',
  date: new Date(),
  data: {
    userId: 'user_123',
    action: 'purchase',
    productId: 'prod_456',
    amount: 25.99,
    paymentMethod: 'credit_card'
  }
};

const errorLog: Log = {
  id: 'log_error_001',
  date: new Date(),
  data: {
    level: 'error',
    message: 'Database connection failed',
    component: 'UserService',
    stack: '...'
  }
};
```

## Properties

### data

> **data**: `object`

Defined in: [src/log.ts:50](https://github.com/jac4e/typesit/blob/ecabb79981ed0bfd4e8e4bf22e4c8e38a75cd8c2/src/log.ts#L50)

Flexible data payload containing event-specific information

***

### date

> **date**: `Date`

Defined in: [src/log.ts:48](https://github.com/jac4e/typesit/blob/ecabb79981ed0bfd4e8e4bf22e4c8e38a75cd8c2/src/log.ts#L48)

Timestamp when the logged event occurred

***

### id

> **id**: `string`

Defined in: [src/log.ts:46](https://github.com/jac4e/typesit/blob/ecabb79981ed0bfd4e8e4bf22e4c8e38a75cd8c2/src/log.ts#L46)

Unique identifier for this log entry
