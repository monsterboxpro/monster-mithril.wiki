You can inject services into controllers

```coffee
$service 'Hello', class
  world:(val)=>
    console.log "Hello #{var}!"
```

```coffee
$controller 'projects/index', 'Hello', class
  constructor:->
    @Hello.world 'Earth'
```

You can rename the service on injection

```coffee
$controller 'projects/index', {Hola: 'Hello'}, class
  constructor:->
    @Hola.world 'Earth'
```
