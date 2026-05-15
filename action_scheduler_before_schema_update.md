
Allow custom processing before updating a table schema.

## Auto-generated Example

```php
add_action(
   'action_scheduler_before_schema_update',
    function(
        string $table,
        string $db_version
    ) {
        // Your code here.
    },
    10,
    2
);
```

## Parameters

- *`string`* `$table` Name of table being updated.
- *`string`* `$db_version` Existing version of the table being updated.

## Files

- [src/vendor/action-scheduler/classes/abstracts/ActionScheduler_Abstract_Schema.php:68](https://github.com/joedolson/my-calendar/blob/master/src/vendor/action-scheduler/classes/abstracts/ActionScheduler_Abstract_Schema.php#L68)
```php
do_action( 'action_scheduler_before_schema_update', $table, $this->db_version )
```



[← All Hooks](Hooks)
