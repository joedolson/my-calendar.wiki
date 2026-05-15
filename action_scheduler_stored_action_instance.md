
Allow 3rd party code to change the instantiated action for a given hook, args, schedule and group.

## Auto-generated Example

```php
add_filter(
   'action_scheduler_stored_action_instance',
    function(
        ActionScheduler_Action $action,
        string,
        array,
        ActionScheduler_Schedule,
        string,
        int $priority
    ) {
        // Your code here.
        return $action;
    },
    10,
    6
);
```

## Parameters

- *`ActionScheduler_Action`* `$action` The instantiated action.
- `string` $hook The instantiated action's hook. Other variable names: `$hook`
- `array` $args The instantiated action's args. Other variable names: `$args`
- `ActionScheduler_Schedule` $schedule The instantiated action's schedule. Other variable names: `$schedule`
- `string` $group The instantiated action's group. Other variable names: `$group`
- *`int`* `$priority` The action priority.

## Files

- [src/vendor/action-scheduler/classes/ActionScheduler_ActionFactory.php:56](https://github.com/joedolson/my-calendar/blob/master/src/vendor/action-scheduler/classes/ActionScheduler_ActionFactory.php#L56)
```php
apply_filters( 'action_scheduler_stored_action_instance', $action, $hook, $args, $schedule, $group, $priority )
```



[← All Hooks](Hooks)
