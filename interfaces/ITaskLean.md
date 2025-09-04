[**typesit**](../README.md)

***

[typesit](../globals.md) / ITaskLean

# Interface: ITaskLean

Defined in: [src/task.ts:45](https://github.com/jac4e/typesit/blob/ecabb79981ed0bfd4e8e4bf22e4c8e38a75cd8c2/src/task.ts#L45)

Represents a lightweight task definition for background operations.

This interface provides the essential information needed to track and manage
background tasks without including the full execution context or configuration.
It's particularly useful for task listing, monitoring, and basic task control.

## Example

```typescript
// Regular running task
const emailProcessor: ITaskLean = {
  stopped: false,
  name: 'email_queue_processor',
  lastRun: new Date('2023-01-01T10:00:00.000Z'),
  nextRun: new Date('2023-01-01T11:00:00.000Z')
};

// Stopped/completed task
const migration: ITaskLean = {
  stopped: true,
  name: 'database_migration_v2',
  lastRun: new Date('2023-01-01T02:00:00.000Z'),
  nextRun: null
};

// Never-run pending task
const newTask: ITaskLean = {
  stopped: false,
  name: 'new_feature_sync',
  lastRun: null,
  nextRun: new Date('2023-01-02T00:00:00.000Z')
};
```

## Properties

### lastRun

> **lastRun**: `null` \| `Date`

Defined in: [src/task.ts:51](https://github.com/jac4e/typesit/blob/ecabb79981ed0bfd4e8e4bf22e4c8e38a75cd8c2/src/task.ts#L51)

Timestamp of the last task execution, null if never run

***

### name

> **name**: `string`

Defined in: [src/task.ts:49](https://github.com/jac4e/typesit/blob/ecabb79981ed0bfd4e8e4bf22e4c8e38a75cd8c2/src/task.ts#L49)

Human-readable task identifier/name

***

### nextRun

> **nextRun**: `null` \| `Date`

Defined in: [src/task.ts:53](https://github.com/jac4e/typesit/blob/ecabb79981ed0bfd4e8e4bf22e4c8e38a75cd8c2/src/task.ts#L53)

Timestamp of the next scheduled execution, null if not scheduled

***

### stopped

> **stopped**: `boolean`

Defined in: [src/task.ts:47](https://github.com/jac4e/typesit/blob/ecabb79981ed0bfd4e8e4bf22e4c8e38a75cd8c2/src/task.ts#L47)

Whether the task is currently stopped/disabled
