If you're developing a new feature or just generally need to get at some of the application data on the frontend, Entity Loaders are going to be your friend. They abstract away calling the API, handling loading and error state, cache previously loaded objects, invalidating the cache (in some cases) and let you easily perform updates, or create new items.


## Good uses for Entity Loaders

- I need to get a specific X (user, database, etc) and display it.
- I need to get a list of X (databases, questions, etc) and display it.

## Currently available entities:

- Questions, Dashboards, Pulses
- Collections
- Databases, Tables, Fields, Segments, Metrics
- Users, Groups
- Full current list of entities here: https://github.com/metabase/metabase/tree/master/frontend/src/metabase/entities


There are two ways to use loaders, either as React "render prop" components or as React component class decorators ("higher order components").


## Object loading

In this example we're going to load information about a specific database for a new page.

```js
import React from "react"
import Databases from "metabase/entities/databases"


@Databases.load({ id: 4 })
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


This example uses a class decorator to ask for and then display a database with ID 4. If you instead wanted to use a render prop component your code would look like this.


```js
import React from "react"
import Databases from "metabase/entities/databases"

class MyNewPage extends React.Component {
  render () {
    const { database } = this.props
    return (
      <div>
        <Databases.Loader id={4}>
          { ({ database }) =>
              <h1>{database.name}</h1>
          }
        </Databases.Loader>
      </div>
    )	
  }
}
```

Now you most likely don't just want to display just one static item so for cases where some of the values you might need will be dynamic you can use a function to get at the props and return the value you need. If you're using the component approach you can just pass props as you would normally for dynamic values.


```js
@Databases.load({
  id: (state, props) => props.params.databaseId
}))
```

# List loading

Loading a list of items is as easy as applying the `loadList` decorator:

```js
import React from "react"
import Users from "metabase/entities/users"

@Users.loadList()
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

Similar to the object loader's `id` argument you can also pass a `query` object (if the API supports it):

```js
@Users.loadList({
  query: (state, props) => ({ archived: props.showArchivedOnly })
})
```

## Control over loading and error states

By default both `EntityObject` and `EntityList` loaders will handle loading state for you by using `LoadingAndErrorWrapper` under the hood. If for some reason you want to handle loading on your own you can disable this behavior by setting `loadingAndErrorWrapper: false`.

## Wrapped objects

If you pass `wrapped: true` to a loader then the object or objects will be wrapped with helper classes that let you do things like `user.getName()`, `user.delete()`, or `user.update({ name: "new name" )`. Actions are automatically already bound to `dispatch`.

This may incur a performance penalty if there are many objects.

Any additional selectors and actions defined in the entities' `objectSelectors` or `objectActions` will appear as the wrapped object's methods.

## Advanced usage

You can also use the Redux actions and selectors directly, for example, `dispatch(Users.actions.loadList())` and `Users.selectors.getList(state)`.