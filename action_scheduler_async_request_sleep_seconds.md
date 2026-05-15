## Auto-generated Example

```php
add_filter(
   'action_scheduler_async_request_sleep_seconds',
    function(
        int $int,
        $this
    ) {
        // Your code here.
        return $int;
    },
    10,
    2
);
```

## Parameters

- *`int`* `$int`
- `$this`

## Files

- [src/vendor/action-scheduler/classes/ActionScheduler_AsyncRequest_QueueRunner.php:91](https://github.com/joedolson/my-calendar/blob/master/src/vendor/action-scheduler/classes/ActionScheduler_AsyncRequest_QueueRunner.php#L91)
```php
apply_filters( 'action_scheduler_async_request_sleep_seconds', 5, $this )
```



[← All Hooks](Hooks)
