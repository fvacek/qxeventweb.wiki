# qxeventweb wiki!

## Deployment structure
- `rd` - anonymous user
- `@` - user authorized by email, event owner
- `AT` - `API_TOKEN` param or `user_id`
- `DT` - `DB_TOKEN` in `user_id`, `API_TOKEN` is admin `DB_TOKEN`, see [DB access config](https://github.com/fvacek/qxsql/wiki#accessconfig-json)

**SHV tree**
* `qx` - services mount root
  * qxeventd
    * eventctl - `createEvent():api_token[@+rd]`, `readEvent(api_token)[rd]`, `updateEvent(api_token, rec)[@|wr]`, `deleteEvent(api_token)[@|wr]`, `listEvents()[rd]`, `openEvent(id)[rd]`, [recchng](https://github.com/fvacek/qxsql/wiki#recchng)
    * openEvent
      * 1 - `close()[su]`
      * 2
      * 3
   * eventdb
     * 1
       * .app
       * .device
       * sql - `create(rec)[DT|wr]`, `read(id)[rd]`, `update(id,rec)[DT|wr]`, `delete(id)[DT|wr]`, `list()[rd]`, [QxSQL API](https://github.com/fvacek/qxsql/blob/2b7fe206cc734b4d33295e6f0ab907f95232817d/src/sql/mod.rs#L31)
     * 2
     * 3

[SHV TREE yaml doc](https://silicon-heaven.gitlab.io/shvtree/master/tree.html#example-tree)
```yaml
# QX tree definition
---
types:
  ApiToken:
    type: String
nodes:
  qx:
    nodes:
      qxeventd:
        methods:
          createEvent:
            result: ApiToken
```

