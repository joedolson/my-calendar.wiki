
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

- `string` $el Element name. Default 'h4' in grouped templates, h2 on single templates. Other variable names: `$sublevel`
- *`string`* `$type` View type.
- *`string`* `$time` View timeframe.
- *`string`* `$template` Current template.

## Files

- [src/my-calendar-templates.php:2211](https://github.com/joedolson/my-calendar/blob/master/src/my-calendar-templates.php#L2211)
```php
apply_filters( 'mc_subheading_level', $sublevel, $type, $time, 'php' )
```

- [src/my-calendar-templates.php:2259](https://github.com/joedolson/my-calendar/blob/master/src/my-calendar-templates.php#L2259)
```php
apply_filters( 'mc_subheading_level', $sublevel, 'php', '', '' )
```



[← All Hooks](Hooks)
