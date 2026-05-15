## Auto-generated Example

```php
add_action(
   'action_scheduler_begin_execute',
    function(
        $action_id,
        $context
    ) {
        // Your code here.
    },
    10,
    2
);
```

## Parameters

- `$action_id`
- `$context`

## Files

- [src/vendor/action-scheduler/classes/abstracts/ActionScheduler_Abstract_QueueRunner.php:99](https://github.com/joedolson/my-calendar/blob/master/src/vendor/action-scheduler/classes/abstracts/ActionScheduler_Abstract_QueueRunner.php#L99)
```php
do_action( 'action_scheduler_begin_execute', $action_id, $context )
```



[← All Hooks](Hooks)
