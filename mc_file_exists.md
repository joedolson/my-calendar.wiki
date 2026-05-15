
Filter test for whether a file exists. Return true to confirm file exists.

## Auto-generated Example

```php
add_filter(
   'mc_file_exists',
    function(
        {bool} $path,
        {string} $file
    ) {
        // Your code here.
        return $path;
    },
    10,
    2
);
```

## Parameters

- *`{bool}`* `$path` File path.
- *`{string}`* `$file` File name.

## Returns

`{bool}` 

## Files

- [src/my-calendar-core.php:107](https://github.com/joedolson/my-calendar/blob/master/src/my-calendar-core.php#L107)
```php
apply_filters( 'mc_file_exists', false, $file )
```



[← All Hooks](Hooks)
