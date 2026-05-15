
Filter file paths for My Calendar files.

## Auto-generated Example

```php
add_filter(
   'mc_get_file',
    function(
        {string} $path,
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

- *`{string}`* `$path` File path.
- *`{string}`* `$file` File name.

## Returns

`{string}` 

## Files

- [src/my-calendar-core.php:155](https://github.com/joedolson/my-calendar/blob/master/src/my-calendar-core.php#L155)
```php
apply_filters( 'mc_get_file', $path, $file )
```



[← All Hooks](Hooks)
