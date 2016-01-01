A monster-mithril project expects there to be a layouts directory. By default we recommend you place it in `shared/layouts` in your javascripts directory. You should have a `shared/layouts/application.coffee` and a `shared/layouts/popup.coffee` defined.

### Using $layout in views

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

### $layout and popup
When you are creating a popup you do not need to specific the layout in the view. The controller Popup helper will automatically set the layouts view to 'popup'

```coffee
$controller 'users/form', class extends Popup
  pull: ['edit']
```

```coffee
$view 'users/form', class
  render:=>
    m '.fields', 'my fields'
```