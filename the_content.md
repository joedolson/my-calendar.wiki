
Enable running `the_content` filters on My Calendar output.

Allows oembed and block articulation, but may cause other problems.

## Auto-generated Example

```php
add_filter(
   'the_content',
    function( bool $execute ) {
        // Your code here.
        return $execute;
    }
);
```

## Parameters

- *`bool`* `$execute` Whether `the_content` will be run. Default false.

## Files

- [my-calendar-output.php:1480](https://github.com/joedolson/my-calendar/blob/master/my-calendar-output.php#L1480)
```php
apply_filters( 'the_content', $content )
```



[← All Hooks](Hooks)
