## Auto-generated Example

```php
add_action(
   'action_scheduler_failed_fetch_action',
    function(
        $ID,
        $exception
    ) {
        // Your code here.
    },
    10,
    2
);
```

## Parameters

- `$ID` Other variable names: `$action_id`
- `$exception`

## Files

- [src/vendor/action-scheduler/classes/data-stores/ActionScheduler_wpPostStore.php:200](https://github.com/joedolson/my-calendar/blob/master/src/vendor/action-scheduler/classes/data-stores/ActionScheduler_wpPostStore.php#L200)
```php
do_action( 'action_scheduler_failed_fetch_action', $post->ID, $exception )
```

- [src/vendor/action-scheduler/classes/data-stores/ActionScheduler_DBStore.php:370](https://github.com/joedolson/my-calendar/blob/master/src/vendor/action-scheduler/classes/data-stores/ActionScheduler_DBStore.php#L370)
```php
do_action( 'action_scheduler_failed_fetch_action', $action_id, $exception )
```



[← All Hooks](Hooks)
