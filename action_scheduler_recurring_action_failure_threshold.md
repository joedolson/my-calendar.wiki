
Controls the failure threshold for recurring actions.

Before rescheduling a recurring action, we look at its status. If it failed, we then check if all of the most
recent actions (upto the threshold set by this filter) sharing the same hook have also failed: if they have,
that is considered consistent failure and a new instance of the action will not be scheduled.

## Auto-generated Example

```php
add_filter(
   'action_scheduler_recurring_action_failure_threshold',
    function( int $failure_threshold ) {
        // Your code here.
        return $failure_threshold;
    }
);
```

## Parameters

- *`int`* `$failure_threshold` Number of actions of the same hook to examine for failure. Defaults to 5.

## Files

- [src/vendor/action-scheduler/classes/abstracts/ActionScheduler_Abstract_QueueRunner.php:201](https://github.com/joedolson/my-calendar/blob/master/src/vendor/action-scheduler/classes/abstracts/ActionScheduler_Abstract_QueueRunner.php#L201)
```php
apply_filters( 'action_scheduler_recurring_action_failure_threshold', 5 )
```



[← All Hooks](Hooks)
