
Filter the calendar shortcode main body output.

## Auto-generated Example

```php
add_filter(
   'my_calendar_body',
    function( {string} $body ) {
        // Your code here.
        return $body;
    }
);
```

## Parameters

- *`{string}`* `$body` HTML output.

## Returns

`{string}` 

## Files

- [src/my-calendar-output.php:2473](https://github.com/joedolson/my-calendar/blob/master/src/my-calendar-output.php#L2473)
```php
apply_filters( 'my_calendar_body', $body )
```



[← All Hooks](Hooks)
