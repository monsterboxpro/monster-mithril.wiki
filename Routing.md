All monster-mithril web-apps will have a service called Api. This service is auto-injected automatically into all controllers for ease of access. The Api service has its own DSL similar to rails style routing.

```coffee
$service 'Api', class extends ApiBase
  namespace: 'admin/api/v1'
  resources:
    projects: {}
    users:
     collection:
       projects: {}
    tasks: 'create update'
```

#### Standard CRUD

```coffee
$service 'Api', class extends ApiBase
  resources:
    projects: {}
```

will make the following chained methods:

```coffee
Api.projects.index()
Api.projects.show()
Api.projects.create()
Api.projects.edit()
Api.projects.update()
Api.projects.destroy()
```

#### Exclude Actions

If you only want to make certain crud actions available

```coffee
$service 'Api', class extends ApiBase
  resources:
    tasks: 'create update'
```

will make the following chained methods:

```coffee
Api.tasks.create()
Api.tasks.update()
```

#### Collections

You can specific collection actions.

```coffee
$service 'Api', class extends ApiBase
  resources:
    users:
      collection:
        projects: 'get'
```

You can set the method of the action to be `get', `put`, `post`, `patch`, `delete`

will make the following chained methods:

```coffee
Api.users.index()
Api.users.show()
Api.users.create()
Api.users.edit()
Api.users.update()
Api.users.destroy()
Api.users.projects()
```

#### Members

```coffee
$service 'Api', class extends ApiBase
  resources:
    users:
      member:
        group: 'get'
```

You can set the method of the action to be `get', `put`, `post`, `patch`, `delete`

will make the following chained methods:
```coffee
Api.users.index()
Api.users.show()
Api.users.create()
Api.users.edit()
Api.users.update()
Api.users.destroy()
Api.users.group()
```

A member actions expects you pass it an id, an object with an id or a monster-mithril model.

```coffee
Api.users.group(@model)
Api.users.group({id: 5})
Api.users.group(5)
```

# Event Callbacks

All actions fire back events based on their name.

Action          | Event
----------------|---------------
Api.users.index | `users/index`, `users/index#err`
Api.users.show  | `users/show`, `users/show#err`
Api.users.group | `users/group`, `users/group#err`

In the case of an error eg. 422, then an event will be fired with #err appended to its event name.

### Arguments for Api Action

#### Params for Index,Collection
When you are calling an index or a collection action no arguments are required.
`Api.<table>.<action>(data={}, success=nil, error=nil)`
eg.

```coffee
Api.projects.index()
Api.users.group()
```
#### Params for Show,Member
When you are calling an show or a member action you need to pass in an id, an object with id or a monster-mithril model.
`Api.<table>.<action>(model_id, data={}, success=nil, error=nil)`
eg.

```coffee
Api.projects.index(@model)
Api.users.group({id: 5})
Api.tasks.index(2)
```
