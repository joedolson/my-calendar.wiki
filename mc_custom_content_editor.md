
Filter the editor to use a custom content editor field.

## Auto-generated Example

```php
add_filter(
   'mc_custom_content_editor',
    function(
        string|bool $custom_editor,
        string $value,
        object $data
    ) {
        // Your code here.
        return $custom_editor;
    },
    10,
    3
);
```

## Parameters

- *`string|bool`* `$custom_editor` Bool to use default editor, otherwise the HTML output for your editor.
- *`string`* `$value` Event description.
- *`object`* `$data` Event object.

## Returns

`string|bool` 

## Files

- [my-calendar-event-editor.php:1328](https://github.com/joedolson/my-calendar/blob/master/my-calendar-event-editor.php#L1328)
```php
apply_filters( 'mc_custom_content_editor', false, $value, $data )
```



[← All Hooks](Hooks)
