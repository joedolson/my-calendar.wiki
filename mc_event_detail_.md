
Filter individual display output items. Variable filter name based on `array( 'close', 'inner_title', 'list_title', 'time_html', 'img', 'description', 'short', 'location', 'access', 'link', 'status', 'tickets', 'author', 'host', 'sharing', 'return' );`

## Auto-generated Example

```php
add_filter(
   'mc_event_detail_',
    function(
        string $details,
        object $event
    ) {
        // Your code here.
        return $details;
    },
    10,
    2
);
```

## Parameters

- *`string`* `$details` HTML content for section.
- *`object`* `$event` My Calendar event object.

## Returns

`string` 

## Files

- [templates/legacy-functions.php:328](https://github.com/joedolson/my-calendar/blob/master/templates/legacy-functions.php#L328)
```php
apply_filters( 'mc_event_detail_' . sanitize_title( $value ), ${$value}, $event )
```



[← All Hooks](Hooks)
