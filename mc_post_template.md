
Filter post template when event post is generated.

## Auto-generated Example

```php
add_filter(
   'mc_post_template',
    function(
        {string} $template,
        {array} $terms
    ) {
        // Your code here.
        return $template;
    },
    10,
    2
);
```

## Parameters

- *`{string}`* `$template` Template keyword or structure.
- *`{array}`* `$terms` Terms attached to this event.

## Returns

`{string}` 

## Files

- [src/my-calendar-event-editor.php:87](https://github.com/joedolson/my-calendar/blob/master/src/my-calendar-event-editor.php#L87)
```php
apply_filters( 'mc_post_template', 'details', $terms )
```

- [src/my-calendar-event-editor.php:273](https://github.com/joedolson/my-calendar/blob/master/src/my-calendar-event-editor.php#L273)
```php
apply_filters( 'mc_post_template', 'details', $terms )
```



[← All Hooks](Hooks)
