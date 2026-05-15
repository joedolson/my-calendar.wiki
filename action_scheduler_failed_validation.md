
Runs when action validation fails.

## Auto-generated Example

```php
add_action(
   'action_scheduler_failed_validation',
    function(
        int $action_id,
        Exception $e,
        string $context
    ) {
        // Your code here.
    },
    10,
    3
);
```

## Parameters

- *`int`* `$action_id` Action ID.
- *`Exception`* `$e` Exception instance.
- *`string`* `$context` Execution context.

## Files

- [src/vendor/action-scheduler/classes/abstracts/ActionScheduler_Abstract_QueueRunner.php:152](https://github.com/joedolson/my-calendar/blob/master/src/vendor/action-scheduler/classes/abstracts/ActionScheduler_Abstract_QueueRunner.php#L152)
```php
do_action( 'action_scheduler_failed_validation', $action_id, $e, $context )
```



[← All Hooks](Hooks)
