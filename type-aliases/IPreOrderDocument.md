[**typesit**](../README.md)

***

[typesit](../globals.md) / IPreOrderDocument

# Type Alias: IPreOrderDocument

> **IPreOrderDocument** = `Omit`\<[`IPreOrder`](../interfaces/IPreOrder.md), `"id"`\>

Defined in: [src/ledgers/preorders.ts:147](https://github.com/jac4e/typesit/blob/ecabb79981ed0bfd4e8e4bf22e4c8e38a75cd8c2/src/ledgers/preorders.ts#L147)

Database document interface for MongoDB storage.

This type omits the 'id' field from IPreOrder since MongoDB uses '_id' as the
primary key. Used for database operations and document serialization.
