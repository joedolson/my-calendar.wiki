
Should today's events be counted towards total number of upcoming events. Default `yes`. Any value other than 'no' will be interpreted as 'yes'.

## Auto-generated Example

```php
add_filter(
   'mc_include_today_in_total',
    function( string {string} ) {
        // Your code here.
        return {string};
    }
);
```

## Parameters

- *`string`* `{string}` $in_total Return 'no' to exclude today's events from event count. Default 'yes'. Other variable names: `$yes`

## Returns

`{string}` 'yes' or 'no'.

## Files

- [src/my-calendar-widgets.php:444](https://github.com/joedolson/my-calendar/blob/master/src/my-calendar-widgets.php#L444)
```php
apply_filters( 'mc_include_today_in_total', 'yes' )
```



[← All Hooks](Hooks)
