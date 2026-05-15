
Filter available event accessibility options.

## Auto-generated Example

```php
add_filter(
   'mc_event_access_choices',
    function( {array} $choices ) {
        // Your code here.
        return $choices;
    }
);
```

## Parameters

- *`{array}`* `$choices` Indexed array of choices. Events store only the index.

## Returns

`{array}` 

## Files

- [src/includes/deprecated.php:155](https://github.com/joedolson/my-calendar/blob/master/src/includes/deprecated.php#L155)
```php
apply_filters( 'mc_event_access_choices', $choices )
```



[← All Hooks](Hooks)
