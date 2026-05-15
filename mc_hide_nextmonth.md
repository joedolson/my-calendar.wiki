
Hide events in next or previous month in grid view.

## Auto-generated Example

```php
add_filter(
   'mc_hide_nextmonth',
    function( {bool} $hide ) {
        // Your code here.
        return $hide;
    }
);
```

## Parameters

- *`{bool}`* `$hide` true to hide events not in the currently viewed month.

## Returns

`{bool}` 

## Files

- [src/my-calendar-output.php:2292](https://github.com/joedolson/my-calendar/blob/master/src/my-calendar-output.php#L2292)
```php
apply_filters( 'mc_hide_nextmonth', false )
```



[← All Hooks](Hooks)
