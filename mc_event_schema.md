
Filter JSON/LD event schema data. https://schema.org/event.

## Auto-generated Example

```php
add_filter(
   'mc_event_schema',
    function(
        array $schema,
        object $e,
        array $event
    ) {
        // Your code here.
        return $schema;
    },
    10,
    3
);
```

## Parameters

- *`array`* `$schema` Schema data.
- *`object`* `$e` Event data.
- *`array`* `$event` Event tag array.

## Returns

`array` 

## Files

- [my-calendar-templates.php:2002](https://github.com/joedolson/my-calendar/blob/master/my-calendar-templates.php#L2002)
```php
apply_filters( 'mc_event_schema', $schema, $e, $event )
```



[← All Hooks](Hooks)
