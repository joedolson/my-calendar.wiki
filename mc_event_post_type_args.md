
Filter post type arguments for My Calendar events (mc-events).

## Auto-generated Example

```php
add_filter(
   'mc_event_post_type_args',
    function( {array} $arguments ) {
        // Your code here.
        return $arguments;
    }
);
```

## Parameters

- *`{array}`* `$arguments` Post type arguments.

## Returns

`{array}` 

## Files

- [src/includes/post-types.php:121](https://github.com/joedolson/my-calendar/blob/master/src/includes/post-types.php#L121)
```php
apply_filters( 'mc_event_post_type_args', $arguments )
```



[← All Hooks](Hooks)
