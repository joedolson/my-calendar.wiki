
HTML format for displaying related events on a single event view. Default `{date}, {time}`.

## Auto-generated Example

```php
add_filter(
   'mc_related_template',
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

- *`string`* `$template` Template to use to draw a related event.
- *`object`* `$event` Event object.

## Returns

`string` Unparsed template.

## Files

- [my-calendar-templates.php:1003](https://github.com/joedolson/my-calendar/blob/master/my-calendar-templates.php#L1003)
```php
apply_filters( 'mc_related_template', '{date}, {time}', $event )
```



[← All Hooks](Hooks)
