
Length of My Calendar generated excerpts in words. Default 55.

## Auto-generated Example

```php
add_filter(
   'mc_excerpt_length',
    function( {int} $num_words ) {
        // Your code here.
        return $num_words;
    }
);
```

## Parameters

- *`{int}`* `$num_words` Number of words to use.

## Returns

`{int}` 

## Files

- [src/my-calendar-templates.php:1649](https://github.com/joedolson/my-calendar/blob/master/src/my-calendar-templates.php#L1649)
```php
apply_filters( 'mc_excerpt_length', 55 )
```



[← All Hooks](Hooks)
