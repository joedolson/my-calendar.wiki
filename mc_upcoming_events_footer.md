
Replace the list footer for upcoming events lists. Default value `</ul></div>`.

## Auto-generated Example

```php
add_filter(
   'mc_upcoming_events_footer',
    function( {string} $header ) {
        // Your code here.
        return $header;
    }
);
```

## Parameters

- *`{string}`* `$header` Existing upcoming events footer HTML.

## Returns

`{string}` List header HTML.

## Files

- [src/my-calendar-widgets.php:263](https://github.com/joedolson/my-calendar/blob/master/src/my-calendar-widgets.php#L263)
```php
apply_filters( 'mc_upcoming_events_footer', $footer )
```



[← All Hooks](Hooks)
