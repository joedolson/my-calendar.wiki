
Filter whether any given piece of information should be output.

## Auto-generated Example

```php
add_filter(
   'mc_output_is_visible',
    function(
        bool $return,
        string $feature,
        string $type,
        object|boolean $event
    ) {
        // Your code here.
        return $return;
    },
    10,
    4
);
```

## Parameters

- *`bool`* `$return` Should this piece of data be output.
- *`string`* `$feature` Feature key.
- *`string`* `$type` Type of view.
- *`object|boolean`* `$event` Event object if in event context.

## Returns

`bool` 

## Files

- [includes/conditionals.php:352](https://github.com/joedolson/my-calendar/blob/master/includes/conditionals.php#L352)
```php
apply_filters( 'mc_output_is_visible', $return, $feature, $type, $event )
```



[← All Hooks](Hooks)
