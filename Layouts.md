A monster-mithril project expects there to be a layouts directory. By default we recommend you place it in `shared/layouts` in your javascripts directory.

```coffee
$view 'users/index',
  render:=>
    content = [
      m '.users', 'all yer users'
    ]
    $layout @$, content, layout: 'homepage'
```

```coffee
$view 'users/index',
  layout: true
  render:=>
    m '.users', 'all yer users'
```

```coffee
$view 'users/index', class
  layout: 'admin'
  render:=>
    m '.users', 'all yer users'
```