## Auto-generated Example

```php
add_filter(
   'action_scheduler_pastdue_actions_check_interval',
    function(
        $round,
        $threshold_seconds
    ) {
        // Your code here.
        return $round;
    },
    10,
    2
);
```

## Parameters

- `$round`
- `$threshold_seconds`

## Files

- [src/vendor/action-scheduler/classes/ActionScheduler_AdminView.php:200](https://github.com/joedolson/my-calendar/blob/master/src/vendor/action-scheduler/classes/ActionScheduler_AdminView.php#L200)
```php
apply_filters( 'action_scheduler_pastdue_actions_check_interval', round( $threshold_seconds / 4 ), $threshold_seconds )
```



[← All Hooks](Hooks)
