
Filters the post arguments used during an async request.

## Auto-generated Example

```php
add_filter(
   '_query_url',
    function( string $url ) {
        // Your code here.
        return $url;
    }
);
```

## Parameters

- *`string`* `$url`

## Files

- [src/vendor/action-scheduler/lib/WP_Async_Request.php:134](https://github.com/joedolson/my-calendar/blob/master/src/vendor/action-scheduler/lib/WP_Async_Request.php#L134)
```php
apply_filters( $this->identifier . '_query_url', $url )
```



[← All Hooks](Hooks)
