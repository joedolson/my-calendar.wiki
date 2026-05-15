
Filter URL appended on single event view to return to calendar.

## Auto-generated Example

```php
add_filter(
   'mc_return_uri',
    function(
        {string} $url,
        {object} $event
    ) {
        // Your code here.
        return $url;
    },
    10,
    2
);
```

## Parameters

- *`{string}`* `$url` Calendar URL.
- *`{object}`* `$event` My Calendar event object.

## Returns

`{string}` 

## Files

- [src/my-calendar-templates.php:2443](https://github.com/joedolson/my-calendar/blob/master/src/my-calendar-templates.php#L2443)
```php
apply_filters( 'mc_return_uri', mc_get_uri( $event ), $event )
```

- [src/templates/legacy-functions.php:256](https://github.com/joedolson/my-calendar/blob/master/src/templates/legacy-functions.php#L256)
```php
apply_filters( 'mc_return_uri', mc_get_uri( $event ), $event )
```



[← All Hooks](Hooks)
