
Filter classes used on the main My Calendar wrapper element.

## Auto-generated Example

```php
add_filter(
   'mc_body_classes',
    function(
        array $body_classes,
        array $params
    ) {
        // Your code here.
        return $body_classes;
    },
    10,
    2
);
```

## Parameters

- *`array`* `$body_classes` Array of class strings.
- *`array`* `$params` View parameter array.

## Returns

`array` 

## Files

- [my-calendar-output.php:2145](https://github.com/joedolson/my-calendar/blob/master/my-calendar-output.php#L2145)
```php
apply_filters( 'mc_body_classes', $body_classes, $params )
```



[← All Hooks](Hooks)
