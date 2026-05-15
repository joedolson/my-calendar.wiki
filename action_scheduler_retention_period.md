
Filter the minimum scheduled date age for action deletion.

## Auto-generated Example

```php
add_filter(
   'action_scheduler_retention_period',
    function( int $retention_period ) {
        // Your code here.
        return $retention_period;
    }
);
```

## Parameters

- *`int`* `$retention_period` Minimum scheduled age in seconds of the actions to be deleted.

## Files

- [src/vendor/action-scheduler/classes/ActionScheduler_QueueCleaner.php:61](https://github.com/joedolson/my-calendar/blob/master/src/vendor/action-scheduler/classes/ActionScheduler_QueueCleaner.php#L61)
```php
apply_filters( 'action_scheduler_retention_period', $this->month_in_seconds )
```



[← All Hooks](Hooks)
