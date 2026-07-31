
Customize featured image attributes.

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

- *`array`* `$atts` Array of attributes passed to `get_the_post_thumbnail`
- *`object`* `$event` Event object.

## Returns

`array` Array of image attributes.

## Files

- [my-calendar-templates.php:1815](https://github.com/joedolson/my-calendar/blob/master/my-calendar-templates.php#L1815)
```php
apply_filters( 'mc_post_thumbnail_atts', array( 'class' => 'mc-image' ) )
```

- [my-calendar-output.php:782](https://github.com/joedolson/my-calendar/blob/master/my-calendar-output.php#L782)
```php
apply_filters( 'mc_post_thumbnail_atts', array( 'class' => 'mc-image photo ' . $shape ), $event )
```



[← All Hooks](Hooks)
