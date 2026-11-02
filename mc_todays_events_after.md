
Closing elements for today's events list items. Default `</li>`.

## Auto-generated Example

```php
add_filter(
   'mc_todays_events_after',
    function( string $item ) {
        // Your code here.
        return $item;
    }
);
```

## Parameters

- *`string`* `$item` Template HTML closing tag.

## Returns

`string` HTML following each event in today's events lists.

## Files

- [my-calendar-widgets.php:832](https://github.com/joedolson/my-calendar/blob/master/my-calendar-widgets.php#L832)
```php
apply_filters( 'mc_todays_events_after', '</li>' )
```



[← All Hooks](Hooks)
