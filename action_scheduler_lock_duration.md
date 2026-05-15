## Auto-generated Example

```php
add_filter(
   'action_scheduler_lock_duration',
    function(
        self::$lock_duration,
        $lock_type
    ) {
        // Your code here.
        return self::$lock_duration;
    },
    10,
    2
);
```

## Parameters

- `self::$lock_duration`
- `$lock_type`

## Files

- [src/vendor/action-scheduler/classes/abstracts/ActionScheduler_Lock.php:59](https://github.com/joedolson/my-calendar/blob/master/src/vendor/action-scheduler/classes/abstracts/ActionScheduler_Lock.php#L59)
```php
apply_filters( 'action_scheduler_lock_duration', self::$lock_duration, $lock_type )
```



[← All Hooks](Hooks)
