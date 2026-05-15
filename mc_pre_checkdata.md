
Filter posted data before performing event data checks.

## Auto-generated Example

```php
add_filter(
   'mc_pre_checkdata',
    function(
        {array} $post,
        {string} $action,
        {int} $i
    ) {
        // Your code here.
        return $post;
    },
    10,
    3
);
```

## Parameters

- *`{array}`* `$post` Post data.
- *`{string}`* `$action` Action performed (edit, copy, add).
- *`{int}`* `$i` Current event index if parsing multiple events.

## Returns

`{array}` 

## Files

- [src/my-calendar-event-editor.php:2207](https://github.com/joedolson/my-calendar/blob/master/src/my-calendar-event-editor.php#L2207)
```php
apply_filters( 'mc_pre_checkdata', $post, $action, $i )
```



[← All Hooks](Hooks)
