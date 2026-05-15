## Auto-generated Example

```php
add_action(
   'action_scheduler_stored_action',
    function( $post_id ) {
        // Your code here.
    }
);
```

## Parameters

- `$post_id` Other variable names: `$action_id`

## Files

- [src/vendor/action-scheduler/classes/data-stores/ActionScheduler_wpPostStore.php:45](https://github.com/joedolson/my-calendar/blob/master/src/vendor/action-scheduler/classes/data-stores/ActionScheduler_wpPostStore.php#L45)
```php
do_action( 'action_scheduler_stored_action', $post_id )
```

- [src/vendor/action-scheduler/classes/data-stores/ActionScheduler_DBStore.php:133](https://github.com/joedolson/my-calendar/blob/master/src/vendor/action-scheduler/classes/data-stores/ActionScheduler_DBStore.php#L133)
```php
do_action( 'action_scheduler_stored_action', $action_id )
```



[← All Hooks](Hooks)
