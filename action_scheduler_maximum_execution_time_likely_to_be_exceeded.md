## Auto-generated Example

```php
add_filter(
   'action_scheduler_maximum_execution_time_likely_to_be_exceeded',
    function(
        $likely_to_be_exceeded,
        $this,
        $processed_actions,
        $execution_time,
        $max_execution_time
    ) {
        // Your code here.
        return $likely_to_be_exceeded;
    },
    10,
    5
);
```

## Parameters

- `$likely_to_be_exceeded`
- `$this`
- `$processed_actions`
- `$execution_time`
- `$max_execution_time`

## Files

- [src/vendor/action-scheduler/classes/abstracts/ActionScheduler_Abstract_QueueRunner.php:320](https://github.com/joedolson/my-calendar/blob/master/src/vendor/action-scheduler/classes/abstracts/ActionScheduler_Abstract_QueueRunner.php#L320)
```php
apply_filters( 'action_scheduler_maximum_execution_time_likely_to_be_exceeded', $likely_to_be_exceeded, $this, $processed_actions, $execution_time, $max_execution_time )
```



[← All Hooks](Hooks)
