## Auto-generated Example

```php
add_filter(
   'action_scheduler_failure_period',
    function( $time_limit ) {
        // Your code here.
        return $time_limit;
    }
);
```

## Parameters

- `$time_limit`

## Files

- [src/vendor/action-scheduler/classes/ActionScheduler_QueueCleaner.php:207](https://github.com/joedolson/my-calendar/blob/master/src/vendor/action-scheduler/classes/ActionScheduler_QueueCleaner.php#L207)
```php
apply_filters( 'action_scheduler_failure_period', $time_limit )
```



[← All Hooks](Hooks)
