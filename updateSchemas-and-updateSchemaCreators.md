updateSchemas (uS) are objects that describe an event that results in a new state for the redux store.  updateSchemasCreators (uSC) are functions that create updateSchemas.  Each uS has a type that determines the what else is in the uS.  Generally, though, each uS has a serviceOptions object, containing the information needed for network communication, and actionGroup(s), containing actions, which get dispatched to redux reducer functions.


uS that update the store directly, no network communication

```javascript 
{
  type: 'store',
  actions: {
     // action objects
  }
}
```


uS that get data from an api endpoint, and update the store based on that data

```javascript 
{
  type: 'api',
  serviceOptions: {
    // [axios config object](https://github.com/axios/axios#request-config)
  },
  successActions: {
     // action objects that run on successful operations
  },
  failureActions: {
     // action objects that run in case of error
  },
  afterActions: {
     // action objects that run no matter what 
  },
}
```
 

## Naming conventions

uSC's should start with "create", "update", "delete", "set", "getAll", or "setAll", and end with the branch or location being affected. 

