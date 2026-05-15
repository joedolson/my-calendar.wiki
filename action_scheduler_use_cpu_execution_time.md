## Auto-generated Example

```php
add_filter(
   'action_scheduler_use_cpu_execution_time',
    function( $defined ) {
        // Your code here.
        return $defined;
    }
);
```

## Parameters

- `$defined`

## Files

- [src/vendor/action-scheduler/classes/abstracts/ActionScheduler_Abstract_QueueRunner.php:290](https://github.com/joedolson/my-calendar/blob/master/src/vendor/action-scheduler/classes/abstracts/ActionScheduler_Abstract_QueueRunner.php#L290)
```php
apply_filters( 'action_scheduler_use_cpu_execution_time', defined( 'PANTHEON_ENVIRONMENT' ) )
```



[← All Hooks](Hooks)
