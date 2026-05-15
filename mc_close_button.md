
Filter event modal close button label.

## Auto-generated Example

```php
add_filter(
   'mc_close_button',
    function( {string} $close ) {
        // Your code here.
        return $close;
    }
);
```

## Parameters

- *`{string}`* `$close` HTML or text string to use as label of close button.

## Returns

`{string}` 

## Files

- [src/my-calendar-output.php:677](https://github.com/joedolson/my-calendar/blob/master/src/my-calendar-output.php#L677)
```php
apply_filters( 'mc_close_button', "<span class='dashicons dashicons-dismiss' aria-hidden='true'></span><span class='screen-reader-text'>Close</span>" )
```



[← All Hooks](Hooks)
