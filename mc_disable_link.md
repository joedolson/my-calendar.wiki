
Display details links globally from main calendar view.

## Auto-generated Example

```php
add_filter(
   'mc_disable_link',
    function(
        bool $no_link,
        array $data
    ) {
        // Your code here.
        return $no_link;
    },
    10,
    2
);
```

## Parameters

- *`bool`* `$no_link` True to disable link.
- *`array`* `$data` Event data array.

## Returns

`bool` 

## Files

- [my-calendar-output.php:455](https://github.com/joedolson/my-calendar/blob/master/my-calendar-output.php#L455)
```php
apply_filters( 'mc_disable_link', false, $tags )
```

- [my-calendar-output.php:973](https://github.com/joedolson/my-calendar/blob/master/my-calendar-output.php#L973)
```php
apply_filters( 'mc_disable_link', false, array() )
```



[← All Hooks](Hooks)
