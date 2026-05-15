
Filter url to get My Calendar stylesheet.

## Auto-generated Example

```php
add_filter(
   'mc_registered_stylesheet',
    function( {string} ) {
        // Your code here.
        return {string};
    }
);
```

## Parameters

- `{string}` $stylesheet URL to locate My Calendar's stylesheet. Other variable names: `$mc_get_style_path_url`

## Returns

`{string}` 

## Files

- [src/my-calendar-core.php:287](https://github.com/joedolson/my-calendar/blob/master/src/my-calendar-core.php#L287)
```php
apply_filters( 'mc_registered_stylesheet', mc_get_style_path( mc_get_option( 'css_file' ), 'url' ) )
```

- [src/my-calendar-core.php:796](https://github.com/joedolson/my-calendar/blob/master/src/my-calendar-core.php#L796)
```php
apply_filters( 'mc_registered_stylesheet', mc_get_style_path( mc_get_option( 'css_file' ), 'url' ) )
```

- [src/my-calendar-core.php:922](https://github.com/joedolson/my-calendar/blob/master/src/my-calendar-core.php#L922)
```php
apply_filters( 'mc_registered_stylesheet', mc_get_style_path( mc_get_option( 'css_file' ), 'url' ) )
```



[← All Hooks](Hooks)
