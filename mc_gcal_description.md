
Filter `details` parameter added to Google Calendar link. Default `&details=$description`. Return value needs to be URL encoded.

## Auto-generated Example

```php
add_filter(
   'mc_gcal_description',
    function(
        string $param,
        string $description
    ) {
        // Your code here.
        return $param;
    },
    10,
    2
);
```

## Parameters

- *`string`* `$param` Encoded parameter.
- *`string`* `$description` Unencoded original description.

## Returns

`string` Encoded parameter.

## Files

- [my-calendar-templates.php:539](https://github.com/joedolson/my-calendar/blob/master/my-calendar-templates.php#L539)
```php
apply_filters( 'mc_gcal_description', '&details=' . rawurlencode( wp_unslash( trim( $description ) ) ), $description )
```



[← All Hooks](Hooks)
