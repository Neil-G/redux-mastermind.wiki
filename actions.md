actions are objects that describe how the store should update.  All actions have a location key, which is an array of strings describing the location in the redux store you are operating on.  This must have at least one item that is a string. Other than that, there are only two considerations when structuring an action:

1. Whether you want to set, update, or a delete a value in the store.
2. Whether your interaction with the store depends on data from some network activity (i.e., api call)

I'll use a todo example to illustrate how to use actions

## Updating the store, without network activity

set the todo in the store
```javascript
{
  location: [ 'todos', 'todoId' ],
  value: { title: 'example todo', isComplete: false }
}

/****

 store = { 
    todos: {
      todoId: {
        title: 'example todo',
        isComplete: false
      }
    }
  }

*****/
```

update the todo in the store
```javascript
{
  location: [ 'todos', 'todoId' ],
  updateFunction: ({ fromJS }, val) => {
    // val is whatever the location array is pointing to, 
    // if it's and object or array, it will be an Immutable List or Map
    // and needed to be turned into JS first before you operate on it 
    // (you can also do your operations in Immutable)
    let todo = val.toJS() 
    todo.isComplete = true
    return fromJS(todo) // convert back to Immutable before returning it to the store
  }
}

/*
*
* store = { 
*    todos: {
*      todoId: {
*        title: 'example todo',
*        isComplete: true
*      }
*    }
*  }
*
*/
```


delete a todo in the store
```javascript
{
  location: [ 'todos', 'todoId' ]  // only providing a location deletes that part of the store
} 

/*
*
* store = { 
*    todos: {
*    }
*  }
*
*/
```


## Updating the store, with network activity

This will be generally the same as without network activity, except instead of location and value, you can use locationFunction and valueFunction.

```javascript

/*  
assuming our api call returned data in the format
   {
     data: {
      todo: {
        id: _td1,
        title: 'example todo',
        isComplete: false,
      }
    }
 }
*/ 

{
  locationFunction: ({ res }) => {
    const id = res.data.todo.id
    return [ 'todos', id ]
  },
  valueFunction: ({ res }) => {
    return res.data.todo
  } 
}

/*
*
* store = { 
*    todos: {
*      todoId: {
*        title: 'example todo',
*        isComplete: false
*      }
*    }
*  }
*
*/
```

