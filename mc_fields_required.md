
Generate errors for required fields.

## Auto-generated Example

```php
add_filter(
   'mc_fields_required',
    function(
        {string} $errors,
        {array} $submit
    ) {
        // Your code here.
        return $errors;
    },
    10,
    2
);
```

## Parameters

- *`{string}`* `$errors` HTML output for errors.
- *`{array}`* `$submit` Submitted data being tested.

## Returns

`{string}` 

## Files

- [src/my-calendar-event-editor.php:2606](https://github.com/joedolson/my-calendar/blob/master/src/my-calendar-event-editor.php#L2606)
```php
apply_filters( 'mc_fields_required', $errors, $submit )
```



[← All Hooks](Hooks)
