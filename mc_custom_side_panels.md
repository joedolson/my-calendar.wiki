
Inject a sidebar panel in the My Calendar admin. Does not replace existing panels.

## Auto-generated Example

```php
add_filter(
   'mc_custom_sidebar_panels',
    function( {array} $add ) {
        // Your code here.
        return $add;
    }
);
```

## Parameters

- *`{array}`* `$add` Associative array with headings as keys and content as values.

## Returns

`{array}` Associative array with all extra sidebars.

## Files

- [src/my-calendar.php:361](https://github.com/joedolson/my-calendar/blob/master/src/my-calendar.php#L361)
```php
apply_filters( 'mc_custom_sidebar_panels', $add )
```



[← All Hooks](Hooks)
