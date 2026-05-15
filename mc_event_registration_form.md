
Filter event registration form for event input.

## Auto-generated Example

```php
add_filter(
   'mc_event_registration_form',
    function(
        {string} $form,
        {bool} $has_data,
        {object} $data,
        {string} $context
    ) {
        // Your code here.
        return $form;
    },
    10,
    4
);
```

## Parameters

- *`{string}`* `$form` Default form HTML output.
- *`{bool}`* `$has_data` If this event has data.
- *`{object}`* `$data` Event object.
- *`{string}`* `$context` Admin context.

## Returns

`{string}` 

## Files

- [src/my-calendar-event-editor.php:3093](https://github.com/joedolson/my-calendar/blob/master/src/my-calendar-event-editor.php#L3093)
```php
apply_filters( 'mc_event_registration_form', $form, $has_data, $data, 'admin' )
```



[← All Hooks](Hooks)
