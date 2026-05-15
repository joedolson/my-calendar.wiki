
Filter list event heading level. Default 'h3'.

## Auto-generated Example

```php
add_filter(
   'mc_heading_level_list',
    function(
        {string} $hlevel,
        {string} $type,
        {string} $time,
        {string} $template
    ) {
        // Your code here.
        return $hlevel;
    },
    10,
    4
);
```

## Parameters

- *`{string}`* `$hlevel` Default heading level element.
- *`{string}`* `$type` View type.
- *`{string}`* `$time` View timeframe.
- *`{string}`* `$template` Current template.

## Returns

`{string}` 

## Files

- [src/templates/legacy-functions.php:131](https://github.com/joedolson/my-calendar/blob/master/src/templates/legacy-functions.php#L131)
```php
apply_filters( 'mc_heading_level_list', $hlevel, $type, $time, $template )
```



[← All Hooks](Hooks)
