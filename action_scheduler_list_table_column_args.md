## Auto-generated Example

```php
add_filter(
   'action_scheduler_list_table_column_args',
    function(
        string $value,
        $row
    ) {
        // Your code here.
        return $value;
    },
    10,
    2
);
```

## Parameters

- *`string`* `$value` Other variable names: `$row_html`
- `$row`

## Files

- [src/vendor/action-scheduler/classes/ActionScheduler_ListTable.php:279](https://github.com/joedolson/my-calendar/blob/master/src/vendor/action-scheduler/classes/ActionScheduler_ListTable.php#L279)
```php
apply_filters( 'action_scheduler_list_table_column_args', '', $row )
```

- [src/vendor/action-scheduler/classes/ActionScheduler_ListTable.php:288](https://github.com/joedolson/my-calendar/blob/master/src/vendor/action-scheduler/classes/ActionScheduler_ListTable.php#L288)
```php
apply_filters( 'action_scheduler_list_table_column_args', $row_html, $row )
```



[← All Hooks](Hooks)
