
Filter the host parameter for a My Calendar view if set as 'current'. Default current user ID.

## Auto-generated Example

```php
add_filter(
   'mc_display_host',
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

- [src/my-calendar-shortcodes.php:99](https://github.com/joedolson/my-calendar/blob/master/src/my-calendar-shortcodes.php#L99)
```php
apply_filters( 'mc_display_host', $user_ID, 'main' )
```

- [src/my-calendar-shortcodes.php:171](https://github.com/joedolson/my-calendar/blob/master/src/my-calendar-shortcodes.php#L171)
```php
apply_filters( 'mc_display_host', $user_ID, 'upcoming' )
```

- [src/my-calendar-shortcodes.php:226](https://github.com/joedolson/my-calendar/blob/master/src/my-calendar-shortcodes.php#L226)
```php
apply_filters( 'mc_display_host', $user_ID, 'today' )
```



[← All Hooks](Hooks)
