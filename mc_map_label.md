
Label for link to Maps for event location.

## Auto-generated Example

```php
add_filter(
   'mc_map_label',
    function(
        string $label,
        string $map_label
    ) {
        // Your code here.
        return $label;
    },
    10,
    2
);
```

## Parameters

- *`string`* `$label` Map to {event name}.
- *`string`* `$map_label` Location name.

## Returns

`string` Label used inside map link.

## Files

- [my-calendar-templates.php:456](https://github.com/joedolson/my-calendar/blob/master/my-calendar-templates.php#L456)
```php
apply_filters( 'mc_map_label', $label, $map_label )
```



[← All Hooks](Hooks)
