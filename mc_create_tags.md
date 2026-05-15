
Execute action before tags are created.

## Auto-generated Example

```php
add_action(
   'mc_create_tags',
    function(
        {object} $object,
        {string} $context
    ) {
        // Your code here.
    },
    10,
    2
);
```

## Parameters

- *`{object}`* `$object` Event object.
- *`{string}`* `$context` Current execution context.

## Files

- [src/my-calendar-templates.php:565](https://github.com/joedolson/my-calendar/blob/master/src/my-calendar-templates.php#L565)
```php
do_action( 'mc_create_tags', $event, $context )
```



[← All Hooks](Hooks)
