
Filter HTML output for navigation 'next' link.

## Auto-generated Example

```php
add_filter(
   'mc_next_link',
    function(
        {string} $next_link,
        {array} $next
    ) {
        // Your code here.
        return $next_link;
    },
    10,
    2
);
```

## Parameters

- *`{string}`* `$next_link` HTML output for link.
- *`{array}`* `$next` Next link parameters.

## Returns

`{string}` 

## Files

- [src/my-calendar-navigation.php:334](https://github.com/joedolson/my-calendar/blob/master/src/my-calendar-navigation.php#L334)
```php
apply_filters( 'mc_next_link', '<li class="my-calendar-next"><button type="button" class="mc-navigation-button" id="mc_next_' . $id . '" data-href="' . $next_link . '">' . wp_kses_post( $next['label'] ) . '<span class="mc-icon" aria-hidden="true"></span></button></li>', $next )
```



[← All Hooks](Hooks)
