
Filter the content of an editing block.

## Auto-generated Example

```php
add_filter(
   'mc_show_block',
    function(
        {string} $return,
        {object} $data,
        {string} $field,
        {bool} $has_data
    ) {
        // Your code here.
        return $return;
    },
    10,
    4
);
```

## Parameters

- *`{string}`* `$return` HTML output of editing fields.
- *`{object}`* `$data` Event object.
- *`{string}`* `$field` Field hook.
- *`{bool}`* `$has_data` If has data.

## Returns

`{string}` 

## Files

- [src/my-calendar-event-editor.php:1488](https://github.com/joedolson/my-calendar/blob/master/src/my-calendar-event-editor.php#L1488)
```php
apply_filters( 'mc_show_block', $return, $data, $field, $has_data )
```



[← All Hooks](Hooks)
