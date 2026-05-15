
Customize the template used to draw the "happening now" shortcode output.

## Auto-generated Example

```php
add_filter(
   'mc_happening_now_template',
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

- [src/my-calendar-events.php:923](https://github.com/joedolson/my-calendar/blob/master/src/my-calendar-events.php#L923)
```php
apply_filters( 'mc_happening_now_template', $template, $event )
```



[← All Hooks](Hooks)
