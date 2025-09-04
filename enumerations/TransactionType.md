[**typesit**](../README.md)

***

[typesit](../globals.md) / TransactionType

# Enumeration: TransactionType

Defined in: [src/ledgers/transaction.ts:27](https://github.com/jac4e/typesit/blob/ecabb79981ed0bfd4e8e4bf22e4c8e38a75cd8c2/src/ledgers/transaction.ts#L27)

Enumeration of transaction types for financial record keeping.
Determines the direction of money flow for the transaction.

## Enumeration Members

### Credit

> **Credit**: `"credit"`

Defined in: [src/ledgers/transaction.ts:31](https://github.com/jac4e/typesit/blob/ecabb79981ed0bfd4e8e4bf22e4c8e38a75cd8c2/src/ledgers/transaction.ts#L31)

Money added to account (refills, refunds, credits)

***

### Debit

> **Debit**: `"debit"`

Defined in: [src/ledgers/transaction.ts:29](https://github.com/jac4e/typesit/blob/ecabb79981ed0bfd4e8e4bf22e4c8e38a75cd8c2/src/ledgers/transaction.ts#L29)

Money removed from account (purchases, fees, withdrawals)
