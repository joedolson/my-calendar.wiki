
Filter url to get My Calendar stylesheet.

## Auto-generated Example

```php
add_filter(
   'mc_registered_stylesheet',
    function( string ) {
        // Your code here.
        return string;
    }
);
```

## Parameters

- `string` $stylesheet URL to locate My Calendar's stylesheet. Other variable names: `$mc_get_style_path_url`

## Returns

`string` 

## Files

- [my-calendar-core.php:289](https://github.com/joedolson/my-calendar/blob/master/my-calendar-core.php#L289)
```php
apply_filters( 'mc_registered_stylesheet', mc_get_style_path( mc_get_option( 'css_file' ), 'url' ) )
```

- [my-calendar-core.php:792](https://github.com/joedolson/my-calendar/blob/master/my-calendar-core.php#L792)
```php
apply_filters( 'mc_registered_stylesheet', mc_get_style_path( mc_get_option( 'css_file' ), 'url' ) )
```

- [my-calendar-core.php:919](https://github.com/joedolson/my-calendar/blob/master/my-calendar-core.php#L919)
```php
apply_filters( 'mc_registered_stylesheet', mc_get_style_path( mc_get_option( 'css_file' ), 'url' ) )
```



[← All Hooks](Hooks)
