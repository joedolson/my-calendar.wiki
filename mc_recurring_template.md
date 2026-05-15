
HTML format for displaying recurring events on a single event view. Default `{date}, {time}`.

## Auto-generated Example

```php
add_filter(
   'mc_recurring_template',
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

- *`{string}`* `$template` Template to use to draw a recurring event.
- *`{object}`* `$event` Event object.

## Returns

`{string}` Unparsed template.

## Files

- [src/my-calendar-templates.php:817](https://github.com/joedolson/my-calendar/blob/master/src/my-calendar-templates.php#L817)
```php
apply_filters( 'mc_recurring_template', '{date}, {time}', $event )
```



[← All Hooks](Hooks)
