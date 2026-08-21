
HTML format for displaying recurring events on a single event view. Default `{date}, {time}`.

## Auto-generated Example

```php
add_filter(
   'mc_recurring_template',
    function(
        string $template,
        object $event
    ) {
        // Your code here.
        return $template;
    },
    10,
    2
);
```

## Parameters

- *`string`* `$template` Template to use to draw a recurring event.
- *`object`* `$event` Event object.

## Returns

`string` Unparsed template.

## Files

- [my-calendar-templates.php:836](https://github.com/joedolson/my-calendar/blob/master/my-calendar-templates.php#L836)
```php
apply_filters( 'mc_recurring_template', '{date}, {time}', $event )
```



[← All Hooks](Hooks)
