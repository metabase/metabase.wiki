# Entity loading

If you're developing a new feature or just generally need to get at some of the application data on the frontend, Entity Loaders are going to be your friend. They abstract away calling the api, handling loading state, and in the case of objects they also let you easily perform updates, or create new items.


## Good uses for EntityLoaders

- I need to get a specific X (user, database, etc) and display it.
- I need to get a list of X (databases, questions, etc) and display it.

## Entity loaders are currently available for:

- Users (object and list)
- Questions (object and list)
- Databases (object and list)
- Dashboards (object and list)
- Collections (object and list)


There are two ways to use loaders, either as React Components or as class decorators. 


## Object example

In this example we're going to load information for a specific database for a new page.


```js
import React from "react"
import { entitiyObjectLoader } from "metabase/entitiers/containers/EntityObjectLoader"


@entityObjectLoader({
  entityType: 'database'
  entityId: 4
})
class MyNewPage extends React.Component {
  render () {
    const { database } = this.props
    return (
      <div>
        <h1>{database.name}</h1>
      </div>
    )	
  }
}
```


This example uses a class decorator to ask for and then display a database with an ID of 4. If you instead wanted to use a component your code would look like this.


```js
import React from "react"
import EntitiyObjectLoader from "metabase/entitiers/containers/EntityObjectLoader"

class MyNewPage extends React.Component {
  render () {
    const { database } = this.props
    return (
      <div>
        <EntityObjectLoader
          entityType="databases"
          entityId="4"
        >
            { ({ database }) =>
                <h1>{database.name}</h1>
            }
        </EntityObjectLoader>
      </div>
    )	
  }
}
```

Now you most likely don't just want to display just one static item so for cases where some of the values you might need will be dynamic you can use a function to get at the props and return the value you need. If you're using the component approach you can just pass props as you would normally for dynamic values.


```js
entityObjectLoader({
  entityType: 'database',
  entityId: (state, props) => props.params.databaseId
}))
```


## Additional options for object loading

There are several other options you can specify when loading objects.




# List loading

Loading a list of items is as easy as specifying which type of entity you'd like to list.


```js

import React from "react"
import { entityListLoader } from "metabase/entities/containers/EntityListLoader"

@entityListLoader({
  entityType: 'users'
})
class MyList extends React.Component {
  render () {
    const { users } = this.props
    return (
      <div>
        { users.map(u => u.first_name) }
      </div>
    )
  }
}
```

## Control over loading

By default both EntityObject and EntityList loaders will handle loading state for you by using `LoadingAndErrorWrapper` under the hood. If for some reason you want to handle loading on your own you can disable this behavior by setting `loadingAndErrorWrapper: false`.

