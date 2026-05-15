
Filter default event heading when in a table.

## Auto-generated Example

```php
add_filter(
   'mc_heading_level_table',
    function(
        {string},
        {string} $type,
        {string} $time,
        {string} $template
    ) {
        // Your code here.
        return {string};
    },
    10,
    4
);
```

## Parameters

- `{string}` $hlevel HTML element. Default 'h3'. Other variable names: `$hlevel`
- *`{string}`* `$type` View type.
- *`{string}`* `$time` View timeframe.
- *`{string}`* `$template` Current template.

## Returns

`{string}` 

## Files

- [src/my-calendar-output.php:498](https://github.com/joedolson/my-calendar/blob/master/src/my-calendar-output.php#L498)
```php
apply_filters( 'mc_heading_level_table', $hlevel, $type, $time, $template )
```



[← All Hooks](Hooks)
