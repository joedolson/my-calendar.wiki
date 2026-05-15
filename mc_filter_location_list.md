
Filter the `where` clause of the location list SQL query. Default empty string.

## Auto-generated Example

```php
add_filter(
   'mc_filter_location_list',
    function(
        {string} $where,
        {string} $datatype
    ) {
        // Your code here.
        return $where;
    },
    10,
    2
);
```

## Parameters

- *`{string}`* `$where` WHERE portion of a SQL query.
- *`{string}`* `$datatype` Type of data this list is ordered by.

## Returns

`{string}` 

## Files

- [src/my-calendar-output.php:2801](https://github.com/joedolson/my-calendar/blob/master/src/my-calendar-output.php#L2801)
```php
apply_filters( 'mc_filter_location_list', '', $datatype )
```



[← All Hooks](Hooks)
