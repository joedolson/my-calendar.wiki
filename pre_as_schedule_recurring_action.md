
Provides an opportunity to short-circuit the default process for enqueuing recurring
actions.

Returning a value other than null from the filter will short-circuit the normal
process. The expectation in such a scenario is that callbacks will return an integer
representing the scheduled action ID (scheduled using some alternative process) or else
zero.

## Auto-generated Example

```php
add_filter(
   'pre_as_schedule_recurring_action',
    function(
        int $pre_option = null,
        int $timestamp,
        int $interval_in_seconds,
        string $hook,
        array $args,
        string $group,
        int $priority,
        bool $unique
    ) {
        // Your code here.
        return null;
    },
    10,
    8
);
```

## Parameters

- *`int|null`* `$pre_option` The value to return instead of the option value.
- *`int`* `$timestamp` When the action will run.
- *`int`* `$interval_in_seconds` How long to wait between runs.
- *`string`* `$hook` Action hook.
- *`array`* `$args` Action arguments.
- *`string`* `$group` Action group.
- *`int`* `$priority` Action priority.
- *`bool`* `$unique` Unique action.

## Files

- [src/vendor/action-scheduler/functions.php:165](https://github.com/joedolson/my-calendar/blob/master/src/vendor/action-scheduler/functions.php#L165)
```php
apply_filters( 'pre_as_schedule_recurring_action', null, $timestamp, $interval_in_seconds, $hook, $args, $group, $priority, $unique )
```



[← All Hooks](Hooks)
