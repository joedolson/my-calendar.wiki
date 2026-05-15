## Auto-generated Example

```php
add_filter(
   'action_scheduler_pastdue_actions_check',
    function(
        $check,
        $num_pastdue_actions,
        $threshold_seconds,
        $threshold_min
    ) {
        // Your code here.
        return $check;
    },
    10,
    4
);
```

## Parameters

- `$check`
- `$num_pastdue_actions`
- `$threshold_seconds`
- `$threshold_min`

## Files

- [src/vendor/action-scheduler/classes/ActionScheduler_AdminView.php:195](https://github.com/joedolson/my-calendar/blob/master/src/vendor/action-scheduler/classes/ActionScheduler_AdminView.php#L195)
```php
apply_filters( 'action_scheduler_pastdue_actions_check', $check, $num_pastdue_actions, $threshold_seconds, $threshold_min )
```



[← All Hooks](Hooks)
