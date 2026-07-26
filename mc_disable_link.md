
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

- [my-calendar-output.php:456](https://github.com/joedolson/my-calendar/blob/master/my-calendar-output.php#L456)
```php
apply_filters( 'mc_disable_link', false, $tags )
```

- [my-calendar-output.php:1000](https://github.com/joedolson/my-calendar/blob/master/my-calendar-output.php#L1000)
```php
apply_filters( 'mc_disable_link', false, array() )
```



[← All Hooks](Hooks)
