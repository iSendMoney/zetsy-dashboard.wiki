## In this wiki, it's a detailed guide on workflow with added code snippets.

### e.g. Auth Architecture
`/` is src in the main directory
```
AuthContext [/contexts/Auth.jsx]
   AuthReducer [/contexts/AuthReducer.jsx]
      Login [...]
      Register [...]
      Forgot [...]
```

`/api/auth.js` consists the all the api calls related to authentication. 