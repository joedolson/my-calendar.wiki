
Format titles displayed in multiple titles on list view. Default ''. Returning any value will shortcircuit standard formatting.

## Auto-generated Example

```php
add_filter(
   'mc_titles_format',
    function(
        {string} $result,
        {array} $titles
    ) {
        // Your code here.
        return $result;
    },
    10,
    2
);
```

## Parameters

- *`{string}`* `$result` Custom format of data in results.
- *`{array}`* `$titles` Array of titles of events on this date.

## Returns

`{string}` 

## Files

- [src/my-calendar-output.php:1191](https://github.com/joedolson/my-calendar/blob/master/src/my-calendar-output.php#L1191)
```php
apply_filters( 'mc_titles_format', '', $titles )
```



[← All Hooks](Hooks)
