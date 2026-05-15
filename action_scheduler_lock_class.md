## Auto-generated Example

```php
add_filter(
   'action_scheduler_lock_class',
    function( string $actionscheduler_optionlock ) {
        // Your code here.
        return $actionscheduler_optionlock;
    }
);
```

## Parameters

- *`string`* `$actionscheduler_optionlock`

## Files

- [src/vendor/action-scheduler/classes/abstracts/ActionScheduler_Lock.php:69](https://github.com/joedolson/my-calendar/blob/master/src/vendor/action-scheduler/classes/abstracts/ActionScheduler_Lock.php#L69)
```php
apply_filters( 'action_scheduler_lock_class', 'ActionScheduler_OptionLock' )
```



[← All Hooks](Hooks)
