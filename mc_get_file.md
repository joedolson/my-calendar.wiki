
Filter file paths for My Calendar files.

## Auto-generated Example

```php
add_filter(
   'mc_get_file',
    function(
        string $path,
        string $file
    ) {
        // Your code here.
        return $path;
    },
    10,
    2
);
```

## Parameters

- *`string`* `$path` File path.
- *`string`* `$file` File name.

## Returns

`string` 

## Files

- [my-calendar-core.php:162](https://github.com/joedolson/my-calendar/blob/master/my-calendar-core.php#L162)
```php
apply_filters( 'mc_get_file', $path, $file )
```



[← All Hooks](Hooks)
