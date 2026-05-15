
Pass a custom template to the upcoming events list. Template can either be a template key referencing a stored template or a template pattern using {} template tags.

## Auto-generated Example

```php
add_filter(
   'mc_upcoming_events_template',
    function( {string} $template ) {
        // Your code here.
        return $template;
    }
);
```

## Parameters

- *`{string}`* `$template` Un-parsed template.

## Returns

`{string}` Template string.

## Files

- [src/my-calendar-widgets.php:86](https://github.com/joedolson/my-calendar/blob/master/src/my-calendar-widgets.php#L86)
```php
apply_filters( 'mc_upcoming_events_template', $args['template'] )
```



[← All Hooks](Hooks)
