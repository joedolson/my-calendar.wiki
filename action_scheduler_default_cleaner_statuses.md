
Filter the statuses when cleaning the queue.

## Auto-generated Example

```php
add_filter(
   'action_scheduler_default_cleaner_statuses',
    function( string[] $default_statuses_to_purge ) {
        // Your code here.
        return $default_statuses_to_purge;
    }
);
```

## Parameters

- *`string[]`* `$default_statuses_to_purge` Action statuses to clean.

## Files

- [src/vendor/action-scheduler/classes/ActionScheduler_QueueCleaner.php:84](https://github.com/joedolson/my-calendar/blob/master/src/vendor/action-scheduler/classes/ActionScheduler_QueueCleaner.php#L84)
```php
apply_filters( 'action_scheduler_default_cleaner_statuses', $this->default_statuses_to_purge )
```



[← All Hooks](Hooks)
