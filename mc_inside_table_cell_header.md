
Filter for inserting content inside the table cell's date heading container.

## Auto-generated Example

```php
add_filter(
   'mc_inside_table_cell_header',
    function(
        string string,
        string $date_is,
        array $events_array
    ) {
        // Your code here.
        return string;
    },
    10,
    3
);
```

## Parameters

- *`string`* `string` $content     The current content inside the table cell's date heading container. Other variable names: `$value`
- *`string`* `$date_is` The current date being processed.
- *`array`* `$events_array` The array of events for the current date.

## Returns

`string` Modified content to be inserted inside the table cell's date heading container.

## Files

- [my-calendar-output.php:2471](https://github.com/joedolson/my-calendar/blob/master/my-calendar-output.php#L2471)
```php
apply_filters( 'mc_inside_table_cell_header', '', $date_is, $events_array )
```

- [my-calendar-output.php:2503](https://github.com/joedolson/my-calendar/blob/master/my-calendar-output.php#L2503)
```php
apply_filters( 'mc_inside_table_cell_header', '', $date_is, array() )
```



[← All Hooks](Hooks)
