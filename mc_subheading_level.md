
Filter subheading levels inside event content.

## Auto-generated Example

```php
add_filter(
   'mc_subheading_level',
    function(
        string,
        string $type,
        string $time,
        string $template
    ) {
        // Your code here.
        return string;
    },
    10,
    4
);
```

## Parameters

- `string` $sublevel Element name. Default 'h4' in grouped templates, h2 on single templates. Other variable names: `$sublevel`
- *`string`* `$type` View type.
- *`string`* `$time` View timeframe.
- *`string`* `$template` Current template.

## Files

- [my-calendar-templates.php:2242](https://github.com/joedolson/my-calendar/blob/master/my-calendar-templates.php#L2242)
```php
apply_filters( 'mc_subheading_level', $sublevel, $type, $time, 'php' )
```

- [my-calendar-templates.php:2290](https://github.com/joedolson/my-calendar/blob/master/my-calendar-templates.php#L2290)
```php
apply_filters( 'mc_subheading_level', $sublevel, 'php', '', '' )
```



[← All Hooks](Hooks)
