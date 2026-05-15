
Filter whether a controllable location field has controlled values.

## Auto-generated Example

```php
add_filter(
   'mc_controlled_field',
    function(
        bool $return,
        string $this_field,
        array $controls
    ) {
        // Your code here.
        return $return;
    },
    10,
    3
);
```

## Parameters

- *`bool`* `$return` True if field has control data, false if not.
- *`string`* `$this_field` The current field being checked.
- *`array`* `$controls` The array of saved data for controlled fields.

## Files

- [src/my-calendar-locations.php:810](https://github.com/joedolson/my-calendar/blob/master/src/my-calendar-locations.php#L810)
```php
apply_filters( 'mc_controlled_field', $return, $this_field, $controls )
```



[← All Hooks](Hooks)
