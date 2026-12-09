
Execute action before tags are created.

## Auto-generated Example

```php
add_action(
   'mc_create_tags',
    function(
        object $object,
        string $context,
        string $type,
        string $process_date
    ) {
        // Your code here.
    },
    10,
    4
);
```

## Parameters

- *`object`* `$object` Event object.
- *`string`* `$context` Current execution context.
- *`string`* `$type` Current view type.
- *`string`* `$process_date` Date being processed.

## Files

- [my-calendar-templates.php:768](https://github.com/joedolson/my-calendar/blob/master/my-calendar-templates.php#L768)
```php
do_action( 'mc_create_tags', $event, $context, $type, $process_date )
```



[← All Hooks](Hooks)
