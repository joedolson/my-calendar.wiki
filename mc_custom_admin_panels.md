
Inject a sidebar panel in the My Calendar admin. Does not replace existing panels.

## Auto-generated Example

```php
add_filter(
   'mc_custom_admin_panels',
    function( array $add ) {
        // Your code here.
        return $add;
    }
);
```

## Parameters

- *`array`* `$add` Associative array with headings as keys and content as values.

## Files

- [my-calendar.php:351](https://github.com/joedolson/my-calendar/blob/master/my-calendar.php#L351)
```php
apply_filters( 'mc_custom_admin_panels', $add )
```



[← All Hooks](Hooks)
