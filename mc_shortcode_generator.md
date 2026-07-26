
Inject custom shortcode generator output. Handles custom shortcode generation.

## Auto-generated Example

```php
add_filter(
   'mc_shortcode_generator',
    function(
        string $output,
        array $post
    ) {
        // Your code here.
        return $output;
    },
    10,
    2
);
```

## Parameters

- *`string`* `$output` Output from handling a POST request.
- *`array`* `$post` $_POST input.

## Returns

`string|array` 

## Files

- [my-calendar-generator.php:40](https://github.com/joedolson/my-calendar/blob/master/my-calendar-generator.php#L40)
```php
apply_filters( 'mc_shortcode_generator', '', $_POST )
```



[← All Hooks](Hooks)
