In Mithril when you want something like a model you would have a json object with attributes that use `m.prop` eg.

```coffee
moment =
  name        : m.prop('')
  description : m.prop('')
  starts_on   : m.prop('')
  ends_on     : m.prop('')
  starts_time : m.prop('9:00 AM')
  ends_time   : m.prop('5:30 PM')
```

We wanted an easy way to set default, reset a model, get all the params of a model as a hash, and easily create instances of a model, so we created monster-mithril model.

### Defining a Model

```coffee
$model 'Moment', class
  columns:
    name        : ''
    description : ''
    starts_on   : ''
    ends_on     : ''
    starts_time : '9:00 AM'
    ends_time   : '5:30 PM'
```

The `$model` expects the definition of columns, the value being passed with set the default value on the `m.prop` for that column

### Calling a model

```coffee
model = new $model('Moment')
```

### Calling an attribute/column

```coffee
model = new $model('Moment')
model.name()
```

A column is simply an `m.prop`.

### model methods

#### Params
```coffee
params = model.params()
```

returns a hash of all the columns values


#### Reset

```coffee
model.reset()
``

reset all the columns values to default values set

```coffee
model.reset({name: 'Andrew'})
```

You can also pass a hash along to set the values.