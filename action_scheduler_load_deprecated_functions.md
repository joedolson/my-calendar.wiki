
Fires when Action Scheduler is ready: it is safe to use the procedural API after this point.

## Auto-generated Example

```php
add_filter(
   'action_scheduler_load_deprecated_functions',
    function( bool $true ) {
        // Your code here.
        return $true;
    }
);
```

## Parameters

- *`bool`* `$true`

## Files

- [src/vendor/action-scheduler/classes/abstracts/ActionScheduler.php:239](https://github.com/joedolson/my-calendar/blob/master/src/vendor/action-scheduler/classes/abstracts/ActionScheduler.php#L239)
```php
apply_filters( 'action_scheduler_load_deprecated_functions', true )
```



[← All Hooks](Hooks)
