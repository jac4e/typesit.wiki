[**typesit**](../README.md)

***

[typesit](../globals.md) / RefillMethods

# Enumeration: RefillMethods

Defined in: [src/ledgers/refill.ts:22](https://github.com/jac4e/typesit/blob/ecabb79981ed0bfd4e8e4bf22e4c8e38a75cd8c2/src/ledgers/refill.ts#L22)

Enumeration of supported payment methods for account refills.
Each method may have different processing requirements and fees.

## Enumeration Members

### Cash

> **Cash**: `"cash"`

Defined in: [src/ledgers/refill.ts:24](https://github.com/jac4e/typesit/blob/ecabb79981ed0bfd4e8e4bf22e4c8e38a75cd8c2/src/ledgers/refill.ts#L24)

Cash payment processed in person

***

### CreditCard

> **CreditCard**: `"creditCard"`

Defined in: [src/ledgers/refill.ts:28](https://github.com/jac4e/typesit/blob/ecabb79981ed0bfd4e8e4bf22e4c8e38a75cd8c2/src/ledgers/refill.ts#L28)

Credit card payment

***

### DebitCard

> **DebitCard**: `"debitCard"`

Defined in: [src/ledgers/refill.ts:30](https://github.com/jac4e/typesit/blob/ecabb79981ed0bfd4e8e4bf22e4c8e38a75cd8c2/src/ledgers/refill.ts#L30)

Debit card payment

***

### Etransfer

> **Etransfer**: `"etransfer"`

Defined in: [src/ledgers/refill.ts:26](https://github.com/jac4e/typesit/blob/ecabb79981ed0bfd4e8e4bf22e4c8e38a75cd8c2/src/ledgers/refill.ts#L26)

Electronic transfer (e-transfer) payment

***

### Stripe

> **Stripe**: `"stripe"`

Defined in: [src/ledgers/refill.ts:32](https://github.com/jac4e/typesit/blob/ecabb79981ed0bfd4e8e4bf22e4c8e38a75cd8c2/src/ledgers/refill.ts#L32)

Stripe payment processing platform
