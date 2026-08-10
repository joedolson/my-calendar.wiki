
Filter URL displayed for 'My Calendar' link in adminbar.

## Auto-generated Example

```php
add_filter(
   'mc_adminbar_uri',
    function( string $url ) {
        // Your code here.
        return $url;
    }
);
```

## Parameters

- *`string`* `$url` Front-end URL for viewing events.

## Returns

`string` 

## Files

- [my-calendar-core.php:1392](https://github.com/joedolson/my-calendar/blob/master/my-calendar-core.php#L1392)
```php
apply_filters( 'mc_adminbar_uri', mc_get_uri() )
```



[← All Hooks](Hooks)
