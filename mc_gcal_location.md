
Filter `location` parameter added to Google Calendar link. Default `&location=$location`. Return value needs to be URL encoded.

## Auto-generated Example

```php
add_filter(
   'mc_gcal_location',
    function(
        {string} $param,
        {string} $location
    ) {
        // Your code here.
        return $param;
    },
    10,
    2
);
```

## Parameters

- *`{string}`* `$param` Encoded parameter.
- *`{string}`* `$location` Unencoded original stringified location..

## Returns

`{string}` Encoded parameter.

## Files

- [src/my-calendar-templates.php:349](https://github.com/joedolson/my-calendar/blob/master/src/my-calendar-templates.php#L349)
```php
apply_filters( 'mc_gcal_location', '&location=' . urlencode( trim( $location ) ), $location )
```



[← All Hooks](Hooks)
