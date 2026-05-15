## Auto-generated Example

```php
add_filter(
   'action_scheduler_check_pastdue_actions',
    function( $current_user_can ) {
        // Your code here.
        return $current_user_can;
    }
);
```

## Parameters

- `$current_user_can`

## Files

- [src/vendor/action-scheduler/classes/ActionScheduler_AdminView.php:145](https://github.com/joedolson/my-calendar/blob/master/src/vendor/action-scheduler/classes/ActionScheduler_AdminView.php#L145)
```php
apply_filters( 'action_scheduler_check_pastdue_actions', current_user_can( 'manage_options' ) )
```



[← All Hooks](Hooks)
