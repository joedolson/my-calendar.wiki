
Enable running `the_content` filters on My Calendar output.

Allows oembed and block articulation, but may cause other problems.

## Auto-generated Example

```php
add_filter(
   'mc_execute_the_content',
    function( bool $execute ) {
        // Your code here.
        return $execute;
    }
);
```

## Parameters

- *`bool`* `$execute` Whether `the_content` will be run. Default false.

## Files

- [src/my-calendar-output.php:1471](https://github.com/joedolson/my-calendar/blob/master/src/my-calendar-output.php#L1471)
```php
apply_filters( 'mc_execute_the_content', false )
```



[← All Hooks](Hooks)
