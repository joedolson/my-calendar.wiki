
Fires after a scheduled action has been completed.

## Auto-generated Example

```php
add_action(
   'action_scheduler_completed_action',
    function( int $action_id ) {
        // Your code here.
    }
);
```

## Parameters

- *`int`* `$action_id` Action ID.

## Files

- [src/vendor/action-scheduler/classes/data-stores/ActionScheduler_wpPostStore.php:1028](https://github.com/joedolson/my-calendar/blob/master/src/vendor/action-scheduler/classes/data-stores/ActionScheduler_wpPostStore.php#L1028)
```php
do_action( 'action_scheduler_completed_action', $action_id )
```

- [src/vendor/action-scheduler/classes/data-stores/ActionScheduler_DBStore.php:1310](https://github.com/joedolson/my-calendar/blob/master/src/vendor/action-scheduler/classes/data-stores/ActionScheduler_DBStore.php#L1310)
```php
do_action( 'action_scheduler_completed_action', $action_id )
```



[← All Hooks](Hooks)
