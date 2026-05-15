## Auto-generated Example

```php
add_filter(
   'action_scheduler_stored_action_class',
    function(
        $action_class,
        $status,
        $hook,
        $args,
        $schedule,
        $group
    ) {
        // Your code here.
        return $action_class;
    },
    10,
    6
);
```

## Parameters

- `$action_class`
- `$status`
- `$hook`
- `$args`
- `$schedule`
- `$group`

## Files

- [src/vendor/action-scheduler/classes/ActionScheduler_ActionFactory.php:41](https://github.com/joedolson/my-calendar/blob/master/src/vendor/action-scheduler/classes/ActionScheduler_ActionFactory.php#L41)
```php
apply_filters( 'action_scheduler_stored_action_class', $action_class, $status, $hook, $args, $schedule, $group )
```



[← All Hooks](Hooks)
