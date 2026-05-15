
Allows 3rd party code to add extra action counts (used in filters in the list table).

## Auto-generated Example

```php
add_filter(
   'action_scheduler_extra_action_counts',
    function( $extra_actions array ) {
        // Your code here.
        return array;
    }
);
```

## Parameters

- *`$extra_actions`* `array` Array with format action_count_identifier => action count.

## Files

- [src/vendor/action-scheduler/classes/abstracts/ActionScheduler_Store.php:175](https://github.com/joedolson/my-calendar/blob/master/src/vendor/action-scheduler/classes/abstracts/ActionScheduler_Store.php#L175)
```php
apply_filters( 'action_scheduler_extra_action_counts', $extra_actions )
```



[← All Hooks](Hooks)
