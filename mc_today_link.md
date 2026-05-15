
Filter HTML output for navigation 'today' link.

## Auto-generated Example

```php
add_filter(
   'mc_today_link',
    function( {string} $today_link ) {
        // Your code here.
        return $today_link;
    }
);
```

## Parameters

- *`{string}`* `$today_link` HTML output for link.

## Returns

`{string}` 

## Files

- [src/my-calendar-navigation.php:360](https://github.com/joedolson/my-calendar/blob/master/src/my-calendar-navigation.php#L360)
```php
apply_filters( 'mc_today_link', '<li class="my-calendar-today"><button type="button" id="mc_today_' . $id . '" data-href="' . $today . '" class="mc-navigation-button today' . $active . '"' . $current . '><span class="mc-icon" aria-hidden="true"></span>' . wp_kses_post( $today_text ) . '</button></li>' )
```



[← All Hooks](Hooks)
