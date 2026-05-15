
Customize the template used to draw the next event shortcode output.

## Auto-generated Example

```php
add_filter(
   'mc_happening_next_template',
    function(
        {string} $template,
        {object} $event
    ) {
        // Your code here.
        return $template;
    },
    10,
    2
);
```

## Parameters

- *`{string}`* `$template` HTML and template tags.
- *`{object}`* `$event` Event object to draw.

## Returns

`{string}` 

## Files

- [src/my-calendar-events.php:1016](https://github.com/joedolson/my-calendar/blob/master/src/my-calendar-events.php#L1016)
```php
apply_filters( 'mc_happening_next_template', $template, $event )
```



[← All Hooks](Hooks)
