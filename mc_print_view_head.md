
Execute action in the `head` element of the My Calendar print view, where wp_head() won't be run.

## Auto-generated Example

```php
add_action(
   'mc_print_view_head',
    function( string $output ) {
        // Your code here.
    }
);
```

## Parameters

- *`string`* `$output` Potential output for My Calendar; default empty string.

## Files

- [templates/my-calendar-print.php:35](https://github.com/joedolson/my-calendar/blob/master/templates/my-calendar-print.php#L35)
```php
do_action( 'mc_print_view_head', '' )
```



[← All Hooks](Hooks)
