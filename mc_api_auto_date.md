
Default date for API 'to' parameter. Default '+ 7 days'.

## Auto-generated Example

```php
add_filter(
   'mc_api_auto_date',
    function( {string} $time ) {
        // Your code here.
        return $time;
    }
);
```

## Parameters

- *`{string}`* `$time` A time string convertable using strtotime.

## Returns

`{string}` 

## Files

- [src/my-calendar-api.php:53](https://github.com/joedolson/my-calendar/blob/master/src/my-calendar-api.php#L53)
```php
apply_filters( 'mc_api_auto_date', $range )
```



[← All Hooks](Hooks)
