
Filter legacy templates status. New templates are intended for release with version 3.5.0 and will be in alpha at least through then.

## Auto-generated Example

```php
add_filter(
   'mc_legacy_templates_enabled',
    function( {bool} ) {
        // Your code here.
        return {bool};
    }
);
```

## Parameters

- `{bool}` $enabled Return 'true' to use legacy templates. Other variable names: `$legacy`

## Returns

`{bool}` 

## Files

- [src/my-calendar-output.php:349](https://github.com/joedolson/my-calendar/blob/master/src/my-calendar-output.php#L349)
```php
apply_filters( 'mc_legacy_templates_enabled', $legacy )
```



[← All Hooks](Hooks)
