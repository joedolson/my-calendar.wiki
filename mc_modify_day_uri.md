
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

- [includes/urls.php:118](https://github.com/joedolson/my-calendar/blob/master/includes/urls.php#L118)
```php
apply_filters( 'mc_modify_day_uri', $mini_uri, $args )
```



[← All Hooks](Hooks)
