
Filter the calendar shortcode main body output.

## Auto-generated Example

```php
add_filter(
   'my_calendar_body',
    function( string $body ) {
        // Your code here.
        return $body;
    }
);
```

## Parameters

- *`string`* `$body` HTML output.

## Returns

`string` 

## Files

- [my-calendar-output.php:2478](https://github.com/joedolson/my-calendar/blob/master/my-calendar-output.php#L2478)
```php
apply_filters( 'my_calendar_body', $body )
```



[← All Hooks](Hooks)
