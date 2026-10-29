
How many years into the future should be shown in the navigation jumpbox. Default '5'.

## Auto-generated Example

```php
add_filter(
   'mc_jumpbox_future_years',
    function(
        int $future,
        string string
    ) {
        // Your code here.
        return $future;
    },
    10,
    2
);
```

## Parameters

- *`int`* `$future` Number of years ahead.
- *`string`* `string` $cid Current calendar ID. '' when running in the shortcode generator. Other variable names: `$cid`, `$value`

## Returns

`int` 

## Files

- [my-calendar-navigation.php:1106](https://github.com/joedolson/my-calendar/blob/master/my-calendar-navigation.php#L1106)
```php
apply_filters( 'mc_jumpbox_future_years', $future, $cid )
```

- [my-calendar-shortcodes.php:707](https://github.com/joedolson/my-calendar/blob/master/my-calendar-shortcodes.php#L707)
```php
apply_filters( 'mc_jumpbox_future_years', 5, '' )
```



[← All Hooks](Hooks)
