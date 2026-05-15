
Perform an action after an occurrence has been imported from Tribe Events Calendar to My Calendar.

## Auto-generated Example

```php
add_action(
   'my_calendar_instance_imported_from_tribe',
    function(
        {int} $tribe_id,
        {int} $mc_event,
        {int} $parent
    ) {
        // Your code here.
    },
    10,
    3
);
```

## Parameters

- *`{int}`* `$tribe_id` Post ID from Tribe Events.
- *`{int}`* `$mc_event` Event ID from My Calendar.
- *`{int}`* `$parent` Parent ID from Tribe.

## Files

- [src/includes/tribe.php:168](https://github.com/joedolson/my-calendar/blob/master/src/includes/tribe.php#L168)
```php
do_action( 'my_calendar_instance_imported_from_tribe', $tribe_id, $mc_event, $parent )
```



[← All Hooks](Hooks)
