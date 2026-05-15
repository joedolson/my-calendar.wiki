
Main heading level. Default `h2`.

## Auto-generated Example

```php
add_filter(
   'mc_heading_level',
    function(
        {string} $hlevel,
        {string} $format,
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

- *`{string}`* `$hlevel` Main heading level.
- *`{string}`* `$format` Current view format.
- *`{string}`* `$time` Current view time frame.
- *`{string}`* `$template` Current view template.

## Returns

`{string}` 

## Files

- [src/my-calendar-output.php:1868](https://github.com/joedolson/my-calendar/blob/master/src/my-calendar-output.php#L1868)
```php
apply_filters( 'mc_heading_level', 'h2', $params['format'], $params['time'], $template )
```



[← All Hooks](Hooks)
