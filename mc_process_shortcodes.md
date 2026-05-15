
Disable shortcode parsing in content. Default 'true'.

## Auto-generated Example

```php
add_filter(
   'mc_process_shortcodes',
    function( string $string_return_string_to_run_do_shortcode_on_calendar_content ) {
        // Your code here.
        return $string_return_string_to_run_do_shortcode_on_calendar_content;
    }
);
```

## Parameters

- *`string`* `$string_return_string_to_run_do_shortcode_on_calendar_content` Other variable names: `$true`

## Returns

`{string}` 

## Files

- [src/my-calendar-output.php:2679](https://github.com/joedolson/my-calendar/blob/master/src/my-calendar-output.php#L2679)
```php
apply_filters( 'mc_process_shortcodes', 'true' )
```



[← All Hooks](Hooks)
