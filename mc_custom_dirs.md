
Filter My Calendar's array of directories to check for custom files. Use to define where your custom templates and styles will be found.

## Auto-generated Example

```php
add_filter(
   'mc_custom_dirs',
    function(
        array $dirs,
        string $type
    ) {
        // Your code here.
        return $dirs;
    },
    10,
    2
);
```

## Parameters

- *`array`* `$dirs` Array of directory paths to check.
- *`string`* `$type` Checking paths or URLs.

## Returns

`array` 

## Files

- [my-calendar-core.php:90](https://github.com/joedolson/my-calendar/blob/master/my-calendar-core.php#L90)
```php
apply_filters( 'mc_custom_dirs', $dirs, $type )
```



[← All Hooks](Hooks)
