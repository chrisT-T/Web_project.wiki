## Run & Test

**On a linux terminal**

```
cd backend
flask run
```

- any env

```
cd frontend
npm install
npm run serve
```

## Interface

### Frontend

The frontend of our web terminal is implemented in the vue-component `webTerminal`.

For each `webTerminal`, we need to assign a **unique** `termName` property to it, which is used to distinguish the terminals.

### Backend

(`token` in backend == `termName` in frontend)

The `fd` and `child_pid` of ptys are saved in dict app.config['fd'] and app.config['child_pid'], the key is the token

#### run()

send post request to '/run'

```json
{
  token: string,
  path: string,
}
```

#### runpdb()

send post request to '/runpdb'

```json
{
  token: string,
  path: string,
  breakpointList: [Number]
}
```

