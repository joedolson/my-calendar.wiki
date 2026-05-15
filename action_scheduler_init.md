
Fires when Action Scheduler is ready: it is safe to use the procedural API after this point.

## Auto-generated Example

```php
add_action(
   'action_scheduler_init',
    function() {
        // Your code here.
    }
);
```

## Files

- [src/vendor/action-scheduler/classes/abstracts/ActionScheduler.php:219](https://github.com/joedolson/my-calendar/blob/master/src/vendor/action-scheduler/classes/abstracts/ActionScheduler.php#L219)
```php
do_action( 'action_scheduler_init' )
```

- [src/vendor/action-scheduler/classes/abstracts/ActionScheduler.php:236](https://github.com/joedolson/my-calendar/blob/master/src/vendor/action-scheduler/classes/abstracts/ActionScheduler.php#L236)
```php
do_action( 'action_scheduler_init' )
```



[← All Hooks](Hooks)
