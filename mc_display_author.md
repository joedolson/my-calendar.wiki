
Filter the author parameter for a My Calendar view if set as 'current'. Default current user ID.

## Auto-generated Example

```php
add_filter(
   'mc_display_author',
    function(
        {int} $user_ID,
        string {string}
    ) {
        // Your code here.
        return $user_ID;
    },
    10,
    2
);
```

## Parameters

- *`{int}`* `$user_ID` Logged-in user ID.
- *`string`* `{string}` $context 'today' to indicate the `my_calendar_today` shortcode is running. Other variable names: `{string} $context 'upcoming' to indicate the `my_calendar_upcoming` shortcode is running.`, `{string} $context 'main' to indicate the `my_calendar` shortcode is running.`, `$main`, `$upcoming`, `$today`

## Returns

`{int}` Valid author ID.

## Files

- [src/my-calendar-shortcodes.php:86](https://github.com/joedolson/my-calendar/blob/master/src/my-calendar-shortcodes.php#L86)
```php
apply_filters( 'mc_display_author', $user_ID, 'main' )
```

- [src/my-calendar-shortcodes.php:158](https://github.com/joedolson/my-calendar/blob/master/src/my-calendar-shortcodes.php#L158)
```php
apply_filters( 'mc_display_author', $user_ID, 'upcoming' )
```

- [src/my-calendar-shortcodes.php:213](https://github.com/joedolson/my-calendar/blob/master/src/my-calendar-shortcodes.php#L213)
```php
apply_filters( 'mc_display_author', $user_ID, 'today' )
```



[← All Hooks](Hooks)
