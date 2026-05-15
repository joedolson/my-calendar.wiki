
Filter JSON/LD event schema data. https://schema.org/event.

## Auto-generated Example

```php
add_filter(
   'mc_event_schema',
    function(
        {array },
        {object} $e,
        {array} $event
    ) {
        // Your code here.
        return };
    },
    10,
    3
);
```

## Parameters

- *`{array`* `}` $schema Schema data.
- *`{object}`* `$e` Event data.
- *`{array}`* `$event` Event tag array.

## Returns

`array` 

## Files

- [src/my-calendar-templates.php:1971](https://github.com/joedolson/my-calendar/blob/master/src/my-calendar-templates.php#L1971)
```php
apply_filters( 'mc_event_schema', $schema, $e, $event )
```



[← All Hooks](Hooks)
