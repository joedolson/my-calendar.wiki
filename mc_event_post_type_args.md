
Filter post type arguments for My Calendar events (mc-events).

## Auto-generated Example

```php
add_filter(
   'mc_event_post_type_args',
    function( array $arguments ) {
        // Your code here.
        return $arguments;
    }
);
```

## Parameters

- *`array`* `$arguments` Post type arguments.

## Returns

`array` 

## Files

- [includes/post-types.php:130](https://github.com/joedolson/my-calendar/blob/master/includes/post-types.php#L130)
```php
apply_filters( 'mc_event_post_type_args', $arguments )
```



[← All Hooks](Hooks)
