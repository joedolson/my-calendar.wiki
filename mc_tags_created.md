
Execute action when tags are created.

## Auto-generated Example

```php
add_action(
   'mc_tags_created',
    function(
        object $object,
        string $context
    ) {
        // Your code here.
    },
    10,
    2
);
```

## Parameters

- *`object`* `$object` Event object.
- *`string`* `$context` Current execution context.

## Files

- [my-calendar-templates.php:1155](https://github.com/joedolson/my-calendar/blob/master/my-calendar-templates.php#L1155)
```php
do_action( 'mc_tags_created', $event, $context )
```



[← All Hooks](Hooks)
