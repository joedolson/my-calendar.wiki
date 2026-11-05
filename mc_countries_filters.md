
Filter the country list before returning.

## Auto-generated Example

```php
add_filter(
   'mc_countries_filters',
    function( array $countries ) {
        // Your code here.
        return $countries;
    }
);
```

## Parameters

- *`array`* `$countries` countries array for filtering.

## Files

- [my-calendar-locations.php:1833](https://github.com/joedolson/my-calendar/blob/master/my-calendar-locations.php#L1833)
```php
apply_filters( 'mc_countries_filters', $countries )
```



[← All Hooks](Hooks)
