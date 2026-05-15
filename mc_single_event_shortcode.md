
Filter shortcode before appending to single event content.

## Auto-generated Example

```php
add_filter(
   'mc_single_event_shortcode',
    function( {string} $shortcode ) {
        // Your code here.
        return $shortcode;
    }
);
```

## Parameters

- *`{string}`* `$shortcode` Shortcode for single event.

## Returns

`{string}` 

## Files

- [src/my-calendar-output.php:1429](https://github.com/joedolson/my-calendar/blob/master/src/my-calendar-output.php#L1429)
```php
apply_filters( 'mc_single_event_shortcode', $shortcode )
```



[← All Hooks](Hooks)
