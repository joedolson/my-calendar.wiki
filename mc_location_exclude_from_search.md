
Should location posts be excluded from search? Default true.

## Auto-generated Example

```php
add_filter(
   'mc_location_exclude_from_search',
    function( bool $exclude ) {
        // Your code here.
        return $exclude;
    }
);
```

## Parameters

- *`bool`* `$exclude` True to exclude.

## Returns

`bool` 

## Files

- [includes/post-types.php:115](https://github.com/joedolson/my-calendar/blob/master/includes/post-types.php#L115)
```php
apply_filters( 'mc_location_exclude_from_search', true )
```



[← All Hooks](Hooks)
