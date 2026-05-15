
HTML format for displaying related events on a single event view. Default `{date}, {time}`.

## Auto-generated Example

```php
add_filter(
   'mc_related_template',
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

- *`{string}`* `$template` Template to use to draw a related event.
- *`{object}`* `$event` Event object.

## Returns

`{string}` Unparsed template.

## Files

- [src/my-calendar-templates.php:800](https://github.com/joedolson/my-calendar/blob/master/src/my-calendar-templates.php#L800)
```php
apply_filters( 'mc_related_template', '{date}, {time}', $event )
```



[← All Hooks](Hooks)
