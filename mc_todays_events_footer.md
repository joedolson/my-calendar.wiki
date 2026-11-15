
Replace the list footer for today's events lists. Default value `</ul>`.

## Auto-generated Example

```php
add_filter(
   'mc_todays_events_footer',
    function( string ) {
        // Your code here.
        return string;
    }
);
```

## Parameters

- `string` $header Existing today's events header HTML. Other variable names: `$footer`

## Returns

`string` List header HTML.

## Files

- [my-calendar-widgets.php:968](https://github.com/joedolson/my-calendar/blob/master/my-calendar-widgets.php#L968)
```php
apply_filters( 'mc_todays_events_footer', $footer )
```



[← All Hooks](Hooks)
