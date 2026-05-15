
Filter the batch size when cleaning the queue.

## Auto-generated Example

```php
add_filter(
   'action_scheduler_cleanup_batch_size',
    function( int $batch_size ) {
        // Your code here.
        return $batch_size;
    }
);
```

## Parameters

- *`int`* `$batch_size` The number of actions to clean in one batch.

## Files

- [src/vendor/action-scheduler/classes/ActionScheduler_QueueCleaner.php:252](https://github.com/joedolson/my-calendar/blob/master/src/vendor/action-scheduler/classes/ActionScheduler_QueueCleaner.php#L252)
```php
apply_filters( 'action_scheduler_cleanup_batch_size', $this->batch_size )
```



[← All Hooks](Hooks)
