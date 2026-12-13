
Filter the My Calendar datepicker output.

## Auto-generated Example

```php
add_filter(
   'mc_datepicker_html',
    function(
        string $output,
        array $args
    ) {
        // Your code here.
        return $output;
    },
    10,
    2
);
```

## Parameters

- *`string`* `$output` Default datepicker output.
- *`array`* `$args` Datepicker setup arguments.

## Returns

`string` 

## Files

- [my-calendar-event-editor.php:1268](https://github.com/joedolson/my-calendar/blob/master/my-calendar-event-editor.php#L1268)
```php
apply_filters( 'mc_datepicker_html', $output, $args )
```



[← All Hooks](Hooks)
