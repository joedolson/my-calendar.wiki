
Run action when a publically submitted event is un-spammed.

## Auto-generated Example

```php
add_action(
   'mcs_complete_submission',
    function(
        {string},
        {string},
        {int|object} $id,
        string $string_action_action_performed
    ) {
        // Your code here.
    },
    10,
    4
);
```

## Parameters

- `{string}` $name Submitter's name. Other variable names: `$name`
- `{string}` $email Submitter's email. Other variable names: `$email`
- *`{int|object}`* `$id` Event ID in bulk actions; event object in single actions.
- *`string`* `$string_action_action_performed` Other variable names: `$edit`

## Files

- [src/my-calendar-event-manager.php:101](https://github.com/joedolson/my-calendar/blob/master/src/my-calendar-event-manager.php#L101)
```php
do_action( 'mcs_complete_submission', $name, $email, $id, 'edit' )
```



[← All Hooks](Hooks)
