
Check whether permalinks are enabled.

## Auto-generated Example

```php
add_filter(
   'mc_use_permalinks',
    function( {string} $option ) {
        // Your code here.
        return $option;
    }
);
```

## Parameters

- *`{string}`* `$option` Value of mc_use_permalinks setting.

## Returns

`{bool}` True value if permalinks are enabled.

## Files

- [src/my-calendar-templates.php:1042](https://github.com/joedolson/my-calendar/blob/master/src/my-calendar-templates.php#L1042)
```php
apply_filters( 'mc_use_permalinks', mc_get_option( 'use_permalinks' ) )
```

- [src/my-calendar-event-editor.php:3159](https://github.com/joedolson/my-calendar/blob/master/src/my-calendar-event-editor.php#L3159)
```php
apply_filters( 'mc_use_permalinks', mc_get_option( 'use_permalinks' ) )
```



[← All Hooks](Hooks)
