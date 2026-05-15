
Filter updated event data prior to saving.

## Auto-generated Example

```php
add_filter(
   'mc_before_save_insert',
    function( {array} $add ) {
        // Your code here.
        return $add;
    }
);
```

## Parameters

- *`{array}`* `$add` Newly added event data.

## Returns

`{array}` 

## Files

- [src/my-calendar-event-editor.php:610](https://github.com/joedolson/my-calendar/blob/master/src/my-calendar-event-editor.php#L610)
```php
apply_filters( 'mc_before_save_insert', $add )
```



[← All Hooks](Hooks)
