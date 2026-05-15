## Auto-generated Example

```php
add_filter(
   'action_scheduler_logger_class',
    function( string $actionscheduler_wpcommentlogger ) {
        // Your code here.
        return $actionscheduler_wpcommentlogger;
    }
);
```

## Parameters

- *`string`* `$actionscheduler_wpcommentlogger`

## Files

- [src/vendor/action-scheduler/classes/abstracts/ActionScheduler_Logger.php:24](https://github.com/joedolson/my-calendar/blob/master/src/vendor/action-scheduler/classes/abstracts/ActionScheduler_Logger.php#L24)
```php
apply_filters( 'action_scheduler_logger_class', 'ActionScheduler_wpCommentLogger' )
```



[← All Hooks](Hooks)
