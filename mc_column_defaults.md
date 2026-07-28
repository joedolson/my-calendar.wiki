## Auto-generated Example

```php
add_filter(
   'mc_column_defaults',
    function( array $string_list ) {
        // Your code here.
        return $string_list;
    }
);
```

## Parameters

- *`array`* `$string_list`

## Files

- [includes/screen-options.php:179](https://github.com/joedolson/my-calendar/blob/master/includes/screen-options.php#L179)
```php
apply_filters(
		'mc_column_defaults',
		array(
			'location' => 'on',
			'author'   => 'on',
			'category' => 'on',
		)
	)
```



[← All Hooks](Hooks)
