
Return to calendar URL from print view.

## Auto-generated Example

```php
add_filter(
   'mc_return_to_calendar',
    function(
        {string} $return_url,
        {array} $add
    ) {
        // Your code here.
        return $return_url;
    },
    10,
    2
);
```

## Parameters

- *`{string}`* `$return_url` URL to return to previous page.
- *`{array}`* `$add` Array of parameters added to this URL.

## Returns

`{string}` 

## Files

- [src/my-calendar-print.php:138](https://github.com/joedolson/my-calendar/blob/master/src/my-calendar-print.php#L138)
```php
apply_filters( 'mc_return_to_calendar', mc_build_url( $add, array( 'feed', 'cid', 'href', 'searched' ), $return_url ), $add )
```



[← All Hooks](Hooks)
