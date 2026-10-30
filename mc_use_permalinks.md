
Check whether permalinks are enabled.

## Auto-generated Example

```php
add_filter(
   'mc_use_permalinks',
    function( string $option ) {
        // Your code here.
        return $option;
    }
);
```

## Parameters

- *`string`* `$option` Value of mc_use_permalinks setting.

## Returns

`bool` Truthy value if permalinks are enabled.

## Files

- [my-calendar-templates.php:1072](https://github.com/joedolson/my-calendar/blob/master/my-calendar-templates.php#L1072)
```php
apply_filters( 'mc_use_permalinks', mc_get_option( 'use_permalinks' ) )
```

- [my-calendar-event-editor.php:3276](https://github.com/joedolson/my-calendar/blob/master/my-calendar-event-editor.php#L3276)
```php
apply_filters( 'mc_use_permalinks', mc_get_option( 'use_permalinks' ) )
```



[← All Hooks](Hooks)
