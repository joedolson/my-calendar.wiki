
Filter the suggested frequency for iCal subscription sources to be rechecked. Default 1440 (One day in minutes).

## Auto-generated Example

```php
add_filter(
   'mc_ical_x_published_ttl',
    function( {int} $ttl ) {
        // Your code here.
        return $ttl;
    }
);
```

## Parameters

- *`{int}`* `$ttl` Refresh interval in minutes.

## Returns

`{int}` 

## Files

- [src/includes/ical.php:41](https://github.com/joedolson/my-calendar/blob/master/src/includes/ical.php#L41)
```php
apply_filters( 'mc_ical_x_published_ttl', 1440 )
```



[← All Hooks](Hooks)
