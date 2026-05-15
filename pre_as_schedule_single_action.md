
Provides an opportunity to short-circuit the default process for enqueuing single
actions.

Returning a value other than null from the filter will short-circuit the normal
process. The expectation in such a scenario is that callbacks will return an integer
representing the scheduled action ID (scheduled using some alternative process) or else
zero.

## Auto-generated Example

```php
add_filter(
   'pre_as_schedule_single_action',
    function(
        int $pre_option = null,
        int $timestamp,
        string $hook,
        array $args,
        string $group,
        int $priorities,
        bool $unique
    ) {
        // Your code here.
        return null;
    },
    10,
    7
);
```

## Parameters

- *`int|null`* `$pre_option` The value to return instead of the option value.
- *`int`* `$timestamp` When the action will run.
- *`string`* `$hook` Action hook.
- *`array`* `$args` Action arguments.
- *`string`* `$group` Action group.
- *`int`* `$priorities` Action priority.
- *`bool`* `$unique` Unique action.

## Files

- [src/vendor/action-scheduler/functions.php:91](https://github.com/joedolson/my-calendar/blob/master/src/vendor/action-scheduler/functions.php#L91)
```php
apply_filters( 'pre_as_schedule_single_action', null, $timestamp, $hook, $args, $group, $priority, $unique )
```



[← All Hooks](Hooks)
