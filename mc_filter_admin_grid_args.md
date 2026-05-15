
Filter arguments used to display the calendar grid view for admins.

## Auto-generated Example

```php
add_filter(
   'mc_filter_admin_grid_args',
    function( {array} $calendar ) {
        // Your code here.
        return $calendar;
    }
);
```

## Parameters

- *`{array}`* `$calendar` Calendar display arguments.

## Returns

`{array}` 

## Files

- [src/my-calendar-event-manager.php:413](https://github.com/joedolson/my-calendar/blob/master/src/my-calendar-event-manager.php#L413)
```php
apply_filters( 'mc_filter_admin_grid_args', $calendar )
```



[← All Hooks](Hooks)
