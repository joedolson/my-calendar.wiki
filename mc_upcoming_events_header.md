
Replace the list header for upcoming events lists. Default value `<div class='mc-event-list-container'><ul id='upcoming-events-$hash' class='mc-event-list upcoming-events'$lang>`.

## Auto-generated Example

```php
add_filter(
   'mc_upcoming_events_header',
    function( {string} $header ) {
        // Your code here.
        return $header;
    }
);
```

## Parameters

- *`{string}`* `$header` Existing upcoming events header HTML.

## Returns

`{string}` List header HTML.

## Files

- [src/my-calendar-widgets.php:253](https://github.com/joedolson/my-calendar/blob/master/src/my-calendar-widgets.php#L253)
```php
apply_filters( 'mc_upcoming_events_header', $header )
```



[← All Hooks](Hooks)
