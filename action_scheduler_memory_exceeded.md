## Auto-generated Example

```php
add_filter(
   'action_scheduler_memory_exceeded',
    function(
        $memory_exceeded,
        $this
    ) {
        // Your code here.
        return $memory_exceeded;
    },
    10,
    2
);
```

## Parameters

- `$memory_exceeded`
- `$this`

## Files

- [src/vendor/action-scheduler/classes/abstracts/ActionScheduler_Abstract_QueueRunner.php:360](https://github.com/joedolson/my-calendar/blob/master/src/vendor/action-scheduler/classes/abstracts/ActionScheduler_Abstract_QueueRunner.php#L360)
```php
apply_filters( 'action_scheduler_memory_exceeded', $memory_exceeded, $this )
```



[← All Hooks](Hooks)
