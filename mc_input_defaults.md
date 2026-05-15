## Auto-generated Example

```php
add_filter(
   'mc_input_defaults',
    function( array $string_list ) {
        // Your code here.
        return $string_list;
    }
);
```

## Parameters

- *`array`* `$string_list`

## Files

- [src/includes/screen-options.php:36](https://github.com/joedolson/my-calendar/blob/master/src/includes/screen-options.php#L36)
```php
apply_filters(
		'mc_input_defaults',
		array(
			'event_short'    => 'on',
			'event_desc'     => 'on',
			'event_category' => 'on',
			'event_image'    => 'on',
			'event_link'     => 'on',
			'event_recurs'   => 'on',
			'event_open'     => 'on',
			'event_location' => 'on',
			'event_access'   => 'on',
			'event_host'     => 'on',
		)
	)
```



[← All Hooks](Hooks)
