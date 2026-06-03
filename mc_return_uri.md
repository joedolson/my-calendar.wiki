
Filter URL appended on single event view to return to calendar.

## Auto-generated Example

```php
add_filter(
   'mc_return_uri',
    function(
        string $url,
        object $event
    ) {
        // Your code here.
        return $url;
    },
    10,
    2
);
```

## Parameters

- *`string`* `$url` Calendar URL.
- *`object`* `$event` My Calendar event object.

## Returns

`string` 

## Files

- [my-calendar-templates.php:2447](https://github.com/joedolson/my-calendar/blob/master/my-calendar-templates.php#L2447)
```php
apply_filters( 'mc_return_uri', mc_get_uri( $event ), $event )
```

- [templates/legacy-functions.php:256](https://github.com/joedolson/my-calendar/blob/master/templates/legacy-functions.php#L256)
```php
apply_filters( 'mc_return_uri', mc_get_uri( $event ), $event )
```



[← All Hooks](Hooks)
