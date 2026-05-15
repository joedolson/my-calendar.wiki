
Filter the HTML for the date jumpbox controls.

## Auto-generated Example

```php
add_filter(
   'mc_jumpbox',
    function(
        {string} $date_switcher,
        {string} $type,
        {string} $time
    ) {
        // Your code here.
        return $date_switcher;
    },
    10,
    3
);
```

## Parameters

- *`{string}`* `$date_switcher` HTML output for control.
- *`{string}`* `$type` Current view format.
- *`{string}`* `$time` Current time frame.

## Returns

`{string}` 

## Files

- [src/my-calendar-navigation.php:1145](https://github.com/joedolson/my-calendar/blob/master/src/my-calendar-navigation.php#L1145)
```php
apply_filters( 'mc_jumpbox', $date_switcher, $type, $time )
```



[← All Hooks](Hooks)
