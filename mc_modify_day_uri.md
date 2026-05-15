
Filter the URI used to link days in the mini calendar.

## Auto-generated Example

```php
add_filter(
   'mc_modify_day_uri',
    function(
        string $mini_uri,
        array $args
    ) {
        // Your code here.
        return $mini_uri;
    },
    10,
    2
);
```

## Parameters

- *`string`* `$mini_uri` The URL generated from settings.
- *`array`* `$args` The arguments passed to the current calendar view.

## Returns

`string` URL.

## Files

- [src/includes/urls.php:119](https://github.com/joedolson/my-calendar/blob/master/src/includes/urls.php#L119)
```php
apply_filters( 'mc_modify_day_uri', $mini_uri, $args )
```



[← All Hooks](Hooks)
