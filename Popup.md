## Define your model

```coffee
$model 'User',
  columns:
    name: ''
```

### Defining a popup controller

```coffee
$controller 'users/form', class extends Popup
  pull: ['edit']
```

### Including your popup into another view

```coffee
$controller 'users/index', class
  constructor:->
    @$ =
      users_form:
        pop: m.prop(false)
        model: $model('User')
```

`@$.users_form` is what will get passed into `$popup 'users/form', @$`

```coffee
$view 'users/index', class
  render:=>
    $popup 'users/form', @$
```

$popup will call the controller app.users.form and view app.users.form and then wrap the render call of users/form with shared/layouts/popup