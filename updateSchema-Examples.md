Let's run through some examples
 
# Local (no api calls)

## Create

Create or set/overwrite data in the store

```javascript
export default (todo) => {
  return {
    type: 'store'
    actions: {
      addATodo: {
        location: ['todos', todo.id]
        value: todo
      }
    }
  }
}
```


## Update

Update something in the store

```javascript
export default ({ todoId, updates }) => {
  return {
    type: 'store'
    actions: {
      updateATodo: {
        location: ['todos', todoId]
        updateFunction: ({ fromJS }, val) => {
          return(
            fromJS(Object.assign({}, val.toJS(), updates)
          )
        }
      }
    }
  }
}
```


## Delete

Delete something in the store

```javascript
export default (todoId) => {
  return {
    type: 'store'
    actions: {
      deleteATodo: {
        location: ['todos', todoId]
      }
    }
  }
}
```


# w/ Api calls

## Create

Create or set/overwrite data in the store

```javascript
export default (todo) => {
  return {
    type: 'store',
    serviceOptions: {
      method: 'POST',
      url: 'api/todos/create',
      body: {
        data: {
          todo
        }  
      }
    },
    beforeActions: {
      displayFetchingNotification: {
        type: 'store',
        location: ['appState', 'isFetching', 'createTodo'],
        value: true
      }
    },
    successActions: {
      addATodoToStore: {
        locationFunction: ({ res }) => {
          return ['todos', res.data.todo.id]
        },
        valueFunction: ({ res }) => {
          return res.data.todo
        }
      }
    }
  }
}
```