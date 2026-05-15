
Filters the post arguments used during an async request.

## Auto-generated Example

```php
add_filter(
   '_post_args',
    function( array $args ) {
        // Your code here.
        return $args;
    }
);
```

## Parameters

- *`array`* `$args`

## Files

- [src/vendor/action-scheduler/lib/WP_Async_Request.php:160](https://github.com/joedolson/my-calendar/blob/master/src/vendor/action-scheduler/lib/WP_Async_Request.php#L160)
```php
apply_filters( $this->identifier . '_post_args', $args )
```



[← All Hooks](Hooks)
