
Filter the number of locations required to trigger a switch between a select input and an autocomplete.

## Auto-generated Example

```php
add_filter(
   'mc_convert_locations_select_to_autocomplete',
    function( int $count ) {
        // Your code here.
        return $count;
    }
);
```

## Parameters

- *`int`* `$count` Number of locations that will remain a select. Default 90.

## Returns

`int` 

## Files

- [my-calendar-core.php:1996](https://github.com/joedolson/my-calendar/blob/master/my-calendar-core.php#L1996)
```php
apply_filters( 'mc_convert_locations_select_to_autocomplete', 90 )
```

- [my-calendar-event-editor.php:2115](https://github.com/joedolson/my-calendar/blob/master/my-calendar-event-editor.php#L2115)
```php
apply_filters( 'mc_convert_locations_select_to_autocomplete', 90 )
```



[← All Hooks](Hooks)
