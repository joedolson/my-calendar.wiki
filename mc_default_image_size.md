
Default image size used for event listings when 'large' image not available. Default 'thumbnail'.

## Auto-generated Example

```php
add_filter(
   'mc_default_image_size',
    function( string $size ) {
        // Your code here.
        return $size;
    }
);
```

## Parameters

- *`string`* `$size` Default image size

## Returns

`string` 

## Files

- [my-calendar-output.php:744](https://github.com/joedolson/my-calendar/blob/master/my-calendar-output.php#L744)
```php
apply_filters( 'mc_default_image_size', $default_size )
```

- [my-calendar-templates.php:1845](https://github.com/joedolson/my-calendar/blob/master/my-calendar-templates.php#L1845)
```php
apply_filters( 'mc_default_image_size', 'thumbnail' )
```



[← All Hooks](Hooks)
