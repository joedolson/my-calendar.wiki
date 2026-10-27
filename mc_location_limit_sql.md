
Customize location limit SQL.

## Auto-generated Example

```php
add_filter(
   'mc_location_limit_sql',
    function(
        string $limit_string,
        string $ltype,
        array $lvalue
    ) {
        // Your code here.
        return $limit_string;
    },
    10,
    3
);
```

## Parameters

- *`string`* `$limit_string` SQL limit for location query.
- *`string`* `$ltype` Ltype value passed.
- *`array`* `$lvalue` Lvalues passed.

## Returns

`string` 

## Files

- [my-calendar-limits.php:319](https://github.com/joedolson/my-calendar/blob/master/my-calendar-limits.php#L319)
```php
apply_filters( 'mc_location_limit_sql', $limit_string, $ltype, $lvalue )
```



[← All Hooks](Hooks)
