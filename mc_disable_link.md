
Display details links globally from main calendar view.

## Auto-generated Example

```php
add_filter(
   'mc_disable_link',
    function(
        {bool} $no_link,
        {array} $data
    ) {
        // Your code here.
        return $no_link;
    },
    10,
    2
);
```

## Parameters

- *`{bool}`* `$no_link` True to disable link.
- *`{array}`* `$data` Event data array.

## Returns

`{bool}` 

## Files

- [src/my-calendar-output.php:453](https://github.com/joedolson/my-calendar/blob/master/src/my-calendar-output.php#L453)
```php
apply_filters( 'mc_disable_link', false, $tags )
```

- [src/my-calendar-output.php:995](https://github.com/joedolson/my-calendar/blob/master/src/my-calendar-output.php#L995)
```php
apply_filters( 'mc_disable_link', false, array() )
```



[← All Hooks](Hooks)
