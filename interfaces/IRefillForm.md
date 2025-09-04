[**typesit**](../README.md)

***

[typesit](../globals.md) / IRefillForm

# Interface: IRefillForm

Defined in: [src/ledgers/refill.ts:87](https://github.com/jac4e/typesit/blob/ecabb79981ed0bfd4e8e4bf22e4c8e38a75cd8c2/src/ledgers/refill.ts#L87)

Form data for initiating a new refill request.
Contains the minimal information required to start a refill process.

## Properties

### account

> **account**: `string`

Defined in: [src/ledgers/refill.ts:89](https://github.com/jac4e/typesit/blob/ecabb79981ed0bfd4e8e4bf22e4c8e38a75cd8c2/src/ledgers/refill.ts#L89)

Account ID that will receive the refill credit

***

### amount

> **amount**: `bigint`

Defined in: [src/ledgers/refill.ts:93](https://github.com/jac4e/typesit/blob/ecabb79981ed0bfd4e8e4bf22e4c8e38a75cd8c2/src/ledgers/refill.ts#L93)

Desired refill amount (excluding fees)

***

### method

> **method**: [`RefillMethods`](../enumerations/RefillMethods.md)

Defined in: [src/ledgers/refill.ts:91](https://github.com/jac4e/typesit/blob/ecabb79981ed0bfd4e8e4bf22e4c8e38a75cd8c2/src/ledgers/refill.ts#L91)

Selected payment method
