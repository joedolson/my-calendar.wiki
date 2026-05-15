
If a recurring action is assessed as consistently failing, it will not be rescheduled. This hook provides a
way to observe and optionally override that assessment.

## Auto-generated Example

```php
add_filter(
   'action_scheduler_recurring_action_is_consistently_failing',
    function(
        bool $is_consistently_failing,
        ActionScheduler_Action $action
    ) {
        // Your code here.
        return $is_consistently_failing;
    },
    10,
    2
);
```

## Parameters

- *`bool`* `$is_consistently_failing` If the action is considered to be consistently failing.
- *`ActionScheduler_Action`* `$action` The action being assessed.

## Files

- [src/vendor/action-scheduler/classes/abstracts/ActionScheduler_Abstract_QueueRunner.php:231](https://github.com/joedolson/my-calendar/blob/master/src/vendor/action-scheduler/classes/abstracts/ActionScheduler_Abstract_QueueRunner.php#L231)
```php
apply_filters(
			'action_scheduler_recurring_action_is_consistently_failing',
			$first_action_id_with_the_same_hook === $first_failing_action_id,
			$action
		)
```



[← All Hooks](Hooks)
