
When an external object cache is in use, and when wp_cache_flush_runtime() is not available, then
normally the cache will not be flushed after processing a batch of actions (to avoid a performance
penalty for other processes).

This filter makes it possible to override this behavior and always flush the cache, even if an external
object cache is in use.

## Auto-generated Example

```php
add_filter(
   'action_scheduler_queue_runner_flush_cache',
    function( bool $flush_cache ) {
        // Your code here.
        return $flush_cache;
    }
);
```

## Parameters

- *`bool`* `$flush_cache` If the cache should be flushed.

## Files

- [src/vendor/action-scheduler/classes/ActionScheduler_QueueRunner.php:234](https://github.com/joedolson/my-calendar/blob/master/src/vendor/action-scheduler/classes/ActionScheduler_QueueRunner.php#L234)
```php
apply_filters( 'action_scheduler_queue_runner_flush_cache', false )
```



[← All Hooks](Hooks)
