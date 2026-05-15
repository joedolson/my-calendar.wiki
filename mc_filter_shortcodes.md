
Filter all template tags after generation.

## Auto-generated Example

```php
add_filter(
   'mc_filter_shortcodes',
    function(
        {array} $e,
        {object} $event
    ) {
        // Your code here.
        return $e;
    },
    10,
    2
);
```

## Parameters

- *`{array}`* `$e` Array of values to be used in template tags.
- *`{object}`* `$event` Event object.

## Returns

`{array}` Array of template tags.

## Files

- [src/my-calendar-templates.php:953](https://github.com/joedolson/my-calendar/blob/master/src/my-calendar-templates.php#L953)
```php
apply_filters( 'mc_filter_shortcodes', $e, $event )
```



[← All Hooks](Hooks)
