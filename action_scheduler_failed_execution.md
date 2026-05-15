
Runs when action execution fails.

## Auto-generated Example

```php
add_action(
   'action_scheduler_failed_execution',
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

- [src/vendor/action-scheduler/classes/abstracts/ActionScheduler_Abstract_QueueRunner.php:143](https://github.com/joedolson/my-calendar/blob/master/src/vendor/action-scheduler/classes/abstracts/ActionScheduler_Abstract_QueueRunner.php#L143)
```php
do_action( 'action_scheduler_failed_execution', $action_id, $e, $context )
```



[← All Hooks](Hooks)
