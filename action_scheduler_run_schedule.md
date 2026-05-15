## Auto-generated Example

```php
add_filter(
   'action_scheduler_run_schedule',
    function( self::WP_CRON_SCHEDULE ) {
        // Your code here.
        return self::WP_CRON_SCHEDULE;
    }
);
```

## Parameters

- `self::WP_CRON_SCHEDULE`

## Files

- [src/vendor/action-scheduler/classes/ActionScheduler_QueueRunner.php:83](https://github.com/joedolson/my-calendar/blob/master/src/vendor/action-scheduler/classes/ActionScheduler_QueueRunner.php#L83)
```php
apply_filters( 'action_scheduler_run_schedule', self::WP_CRON_SCHEDULE )
```



[← All Hooks](Hooks)
