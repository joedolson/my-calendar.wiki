## Auto-generated Example

```php
add_filter(
   'action_scheduler_maximum_execution_time',
    function( $maximum_execution_time ) {
        // Your code here.
        return $maximum_execution_time;
    }
);
```

## Parameters

- `$maximum_execution_time` Other variable names: `$time_limit`

## Files

- [src/vendor/action-scheduler/deprecated/ActionScheduler_Abstract_QueueRunner_Deprecated.php:22](https://github.com/joedolson/my-calendar/blob/master/src/vendor/action-scheduler/deprecated/ActionScheduler_Abstract_QueueRunner_Deprecated.php#L22)
```php
apply_filters( 'action_scheduler_maximum_execution_time', $maximum_execution_time )
```

- [src/vendor/action-scheduler/classes/abstracts/ActionScheduler_Abstract_QueueRunner.php:275](https://github.com/joedolson/my-calendar/blob/master/src/vendor/action-scheduler/classes/abstracts/ActionScheduler_Abstract_QueueRunner.php#L275)
```php
apply_filters( 'action_scheduler_maximum_execution_time', $time_limit )
```



[← All Hooks](Hooks)
