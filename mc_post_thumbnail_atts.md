
Attributes added to My Calendar event images. Default `array( 'class' => 'mc-image' )`. See `get_the_post_thumbnail()` docs at WordPress.org.

## Auto-generated Example

```php
add_filter(
   'mc_post_thumbnail_atts',
    function(
        array $atts,
        object $event = null
    ) {
        // Your code here.
        return $atts;
    }
);
```

## Parameters

- *`array`* `$atts` Array of image attributes.
- *`object`* `$event` Event object.

## Returns

`array` 

## Files

- [my-calendar-output.php:779](https://github.com/joedolson/my-calendar/blob/master/my-calendar-output.php#L779)
```php
apply_filters( 'mc_post_thumbnail_atts', array( 'class' => 'mc-image photo ' . $shape ), $event )
```

- [my-calendar-templates.php:1828](https://github.com/joedolson/my-calendar/blob/master/my-calendar-templates.php#L1828)
```php
apply_filters( 'mc_post_thumbnail_atts', array( 'class' => 'mc-image' ) )
```



[← All Hooks](Hooks)
