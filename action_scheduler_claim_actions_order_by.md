
Sets the order-by clause used in the action claim query.

## Auto-generated Example

```php
add_filter(
   'action_scheduler_claim_actions_order_by',
    function(
        string $order_by_sql,
        string $claim_id,
        array $hooks
    ) {
        // Your code here.
        return $order_by_sql;
    },
    10,
    3
);
```

## Parameters

- *`string`* `$order_by_sql`
- *`string`* `$claim_id` Claim Id.
- *`array`* `$hooks` Hooks to filter for.

## Files

- [src/vendor/action-scheduler/classes/data-stores/ActionScheduler_DBStore.php:1000](https://github.com/joedolson/my-calendar/blob/master/src/vendor/action-scheduler/classes/data-stores/ActionScheduler_DBStore.php#L1000)
```php
apply_filters( 'action_scheduler_claim_actions_order_by', 'ORDER BY priority ASC, attempts ASC, scheduled_date_gmt ASC, action_id ASC', $claim_id, $hooks )
```



[← All Hooks](Hooks)
