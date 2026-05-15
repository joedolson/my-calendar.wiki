
Filters the post arguments used during an async request.

## Auto-generated Example

```php
add_filter(
   '_query_args',
    function( array $url ) {
        // Your code here.
        return $url;
    }
);
```

## Parameters

- *`array`* `$url`

## Files

- [src/vendor/action-scheduler/lib/WP_Async_Request.php:114](https://github.com/joedolson/my-calendar/blob/master/src/vendor/action-scheduler/lib/WP_Async_Request.php#L114)
```php
apply_filters( $this->identifier . '_query_args', $args )
```



[← All Hooks](Hooks)
