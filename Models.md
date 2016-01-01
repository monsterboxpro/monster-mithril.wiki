In Mithril when you want something like a model you would have a json object with attributes with m.prop eg.

```coffee
moment = {
  name: m.prop('')
}
```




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

The columns above are methods `m.prop()`

### Calling a model

```coffee
model = new $model('Moment')
```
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