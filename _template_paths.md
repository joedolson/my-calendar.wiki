
Allow ordered list of template paths to be amended.

## Auto-generated Example

```php
add_filter(
   '_template_paths',
    function( array<string> $file_paths ) {
        // Your code here.
        return $file_paths;
    }
);
```

## Parameters

- *`array<string>`* `$file_paths` Default is directory in child theme at index 1, parent theme at 10, and plugin at 100.

## Files

- [src/includes/class-gamajo-template-loader.php:293](https://github.com/joedolson/my-calendar/blob/master/src/includes/class-gamajo-template-loader.php#L293)
```php
apply_filters( $this->filter_prefix . '_template_paths', $file_paths )
```



[← All Hooks](Hooks)
