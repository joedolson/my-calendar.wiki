
Customize location limit SQL.

## Auto-generated Example

```php
add_filter(
   'mc_location_limit_sql',
    function(
        {string} $limit_string,
        {string} $ltype,
        {string} $lvalue
    ) {
        // Your code here.
        return $limit_string;
    },
    10,
    3
);
```

## Parameters

- *`{string}`* `$limit_string` SQL limit for location query.
- *`{string}`* `$ltype` Ltype value passed.
- *`{string}`* `$lvalue` Lvalue passed.

## Returns

`{string}` 

## Files

- [src/my-calendar-limits.php:311](https://github.com/joedolson/my-calendar/blob/master/src/my-calendar-limits.php#L311)
```php
apply_filters( 'mc_location_limit_sql', $limit_string, $ltype, $lvalue )
```



[← All Hooks](Hooks)
