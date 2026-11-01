
Replace the list header for today's events lists. Default value `<ul id='todays-events-$hash' class='mc-event-list todays-events'$lang>`.

## Auto-generated Example

```php
add_filter(
   'mc_todays_events_header',
    function( string ) {
        // Your code here.
        return string;
    }
);
```

## Parameters

- `string` $header Existing today's events header HTML. Other variable names: `$header`

## Returns

`string` List header HTML.

## Files

- [my-calendar-widgets.php:862](https://github.com/joedolson/my-calendar/blob/master/my-calendar-widgets.php#L862)
```php
apply_filters( 'mc_todays_events_header', $header )
```



[← All Hooks](Hooks)
