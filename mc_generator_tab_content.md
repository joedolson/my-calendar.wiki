
Insert a tab panel into the shortcode generator tabs.

## Auto-generated Example

```php
add_filter(
   'mc_generator_tab_content',
    function(
        {string} $tabs,
        {array} $data
    ) {
        // Your code here.
        return $tabs;
    },
    10,
    2
);
```

## Parameters

- *`{string}`* `$tabs` Tab HTML content.
- *`{array}`* `$data` Data from last generator submission.

## Returns

`{string}` 

## Files

- [src/my-calendar-generator.php:190](https://github.com/joedolson/my-calendar/blob/master/src/my-calendar-generator.php#L190)
```php
apply_filters( 'mc_generator_tab_content', '', $data )
```



[← All Hooks](Hooks)
