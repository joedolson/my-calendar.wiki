
Filter separator used to separate a collection of event titles on the list view day while collapsed.

## Auto-generated Example

```php
add_filter(
   'mc_list_titles_separator',
    function( {string} $separator ) {
        // Your code here.
        return $separator;
    }
);
```

## Parameters

- *`{string}`* `$separator` Separator between titles in list view titles.

## Returns

`{string}` 

## Files

- [src/my-calendar-output.php:1203](https://github.com/joedolson/my-calendar/blob/master/src/my-calendar-output.php#L1203)
```php
apply_filters( 'mc_list_titles_separator', ', ' )
```



[← All Hooks](Hooks)
