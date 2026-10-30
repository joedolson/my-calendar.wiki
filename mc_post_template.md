
Filter post template when event post is generated.

## Auto-generated Example

```php
add_filter(
   'mc_post_template',
    function(
        string $template,
        array $terms
    ) {
        // Your code here.
        return $template;
    },
    10,
    2
);
```

## Parameters

- *`string`* `$template` Template keyword or structure.
- *`array`* `$terms` Terms attached to this event.

## Returns

`string` 

## Files

- [my-calendar-event-editor.php:102](https://github.com/joedolson/my-calendar/blob/master/my-calendar-event-editor.php#L102)
```php
apply_filters( 'mc_post_template', 'details', $terms )
```

- [my-calendar-event-editor.php:294](https://github.com/joedolson/my-calendar/blob/master/my-calendar-event-editor.php#L294)
```php
apply_filters( 'mc_post_template', 'details', $terms )
```



[← All Hooks](Hooks)
