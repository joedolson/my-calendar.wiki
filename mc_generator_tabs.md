
Insert a tab selector button into the shortcode generator tab list.

## Auto-generated Example

```php
add_filter(
   'mc_generator_tabs',
    function( string $tabs ) {
        // Your code here.
        return $tabs;
    }
);
```

## Parameters

- *`string`* `$tabs` Tab HTML content.

## Returns

`string` 

## Files

- [my-calendar-generator.php:168](https://github.com/joedolson/my-calendar/blob/master/my-calendar-generator.php#L168)
```php
apply_filters( 'mc_generator_tabs', '' )
```



[← All Hooks](Hooks)
