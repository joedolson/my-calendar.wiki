## Auto-generated Example

```php
add_action(
   'action_scheduler_after_execute',
    function(
        $action_id,
        $action,
        $context
    ) {
        // Your code here.
    },
    10,
    3
);
```

## Parameters

- `$action_id`
- `$action`
- `$context`

## Files

- [src/vendor/action-scheduler/classes/abstracts/ActionScheduler_Abstract_QueueRunner.php:104](https://github.com/joedolson/my-calendar/blob/master/src/vendor/action-scheduler/classes/abstracts/ActionScheduler_Abstract_QueueRunner.php#L104)
```php
do_action( 'action_scheduler_after_execute', $action_id, $action, $context )
```



[← All Hooks](Hooks)
