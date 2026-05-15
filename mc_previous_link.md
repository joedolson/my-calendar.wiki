
Filter HTML output for navigation 'prev' link.

## Auto-generated Example

```php
add_filter(
   'mc_previous_link',
    function(
        {string} $prev_link,
        {array} $prev
    ) {
        // Your code here.
        return $prev_link;
    },
    10,
    2
);
```

## Parameters

- *`{string}`* `$prev_link` HTML output for link.
- *`{array}`* `$prev` Previous link parameters.

## Returns

`{string}` 

## Files

- [src/my-calendar-navigation.php:311](https://github.com/joedolson/my-calendar/blob/master/src/my-calendar-navigation.php#L311)
```php
apply_filters( 'mc_previous_link', '<li class="my-calendar-prev"><button type="button" class="mc-navigation-button" id="mc_previous_' . $id . '" data-href="' . $prev_link . '"><span class="mc-icon" aria-hidden="true"></span>' . wp_kses_post( $prev['label'] ) . '</button></li>', $prev )
```



[← All Hooks](Hooks)
