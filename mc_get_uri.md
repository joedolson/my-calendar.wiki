
Link to the My Calendar main calendar view.

## Auto-generated Example

```php
add_filter(
   'mc_get_uri',
    function(
        {string} $link,
        {object|string|bool} $event,
        {array} $args
    ) {
        // Your code here.
        return $link;
    },
    10,
    3
);
```

## Parameters

- *`{string}`* `$link` String to return if event link is expired.
- *`{object|string|bool}`* `$event` Event object, string requesting boolean result, or boolean false.
- *`{array}`* `$args` Current view arguments. (Optional).

## Returns

`{string}` URL.

## Files

- [src/my-calendar-templates.php:1134](https://github.com/joedolson/my-calendar/blob/master/src/my-calendar-templates.php#L1134)
```php
apply_filters( 'mc_get_uri', $uri, $event, $args )
```



[← All Hooks](Hooks)
