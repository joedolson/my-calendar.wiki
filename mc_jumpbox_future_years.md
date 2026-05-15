
How many years into the future should be shown in the navigation jumpbox. Default '5'.

## Auto-generated Example

```php
add_filter(
   'mc_jumpbox_future_years',
    function(
        {int} $future,
        string {string}
    ) {
        // Your code here.
        return $future;
    },
    10,
    2
);
```

## Parameters

- *`{int}`* `$future` Number of years ahead.
- *`string`* `{string}` $cid Current calendar ID. '' when running in the shortcode generator. Other variable names: `$value`, `$cid`

## Returns

`{int}` 

## Files

- [src/my-calendar-shortcodes.php:705](https://github.com/joedolson/my-calendar/blob/master/src/my-calendar-shortcodes.php#L705)
```php
apply_filters( 'mc_jumpbox_future_years', 5, '' )
```

- [src/my-calendar-navigation.php:1107](https://github.com/joedolson/my-calendar/blob/master/src/my-calendar-navigation.php#L1107)
```php
apply_filters( 'mc_jumpbox_future_years', $future, $cid )
```



[← All Hooks](Hooks)
