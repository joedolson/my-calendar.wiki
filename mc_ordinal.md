## Auto-generated Example

```php
add_filter(
   'mc_ordinal',
    function(
        $number.$suffix,
        $number,
        $suffix
    ) {
        // Your code here.
        return $number.$suffix;
    },
    10,
    3
);
```

## Parameters

- `$number.$suffix`
- `$number`
- `$suffix`

## Files

- [src/includes/date-utilities.php:356](https://github.com/joedolson/my-calendar/blob/master/src/includes/date-utilities.php#L356)
```php
apply_filters( 'mc_ordinal', $number . $suffix, $number, $suffix )
```



[← All Hooks](Hooks)
