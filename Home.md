# qxeventweb wiki!

## Deployment structure
* [SHV TREE yaml doc](https://silicon-heaven.gitlab.io/shvtree/master/tree.html#example-tree)
* [DB access config](https://github.com/fvacek/qxsql/wiki#accessconfig-json)
* [recchng](https://github.com/fvacek/qxsql/wiki#recchng)

```yaml
# QX tree definition
---
types:
  ApiToken: s # format "AT-xxxxxxx"
  DbToken: s # format "DT-xxxxxxx"
  EventId: i
  EventOwner: s #QxEventWeb user login email
  Record: "{?}"
nodes:
  qx:
    nodes:
      qxeventd:
        methods:
          getApiToken:
            param: EventId
            result: ApiToken
            access: ssrv
            description: Enables admin to get API_TOKEN of event by event_id
          createEvent:
            param: EventOwner
            result: ApiToken
            access: wr
            signal: recchng
            description: If caller access level > wr, then user_id may not be event_owner
          readEvent:
            param: ApiToken
            result: Record
            access: rd
          updateEvent:
            param: [ApiToken,Record]
            result: b
            access: wr
            signal: recchng
          deleteEvent:
            param: ApiToken
            result: b
            access: wr
            signal: recchng
          openEvent:
            param: EventId
            result: Record
            access: rd
          eventList:
            result: "[Record]"
            access: rd
            description: Records returned doesn't contain API_TOKEN
      eventdb:
        nodes:
          1:
            nodes:
              sql: &qx_sql_api
                methods:
                  create:
                    param: "{s:table,{s|i|b|t|n}:record}"
                    result: i
                    signal: recchng
                    access: wr
                    description: If access level < wr, then DB_TOKEN from user_id is used
                  read:
                    param: "{s:table,i:id,{s}|n:fields}"
                    result: "{s|i|b|t|n}|n"
                    access: rd
                  update:
                    param: "{s:table,i:id,{s|i|b|t|n}:record}"
                    result: b
                    signal: recchng
                    access: wr
                    description: If access level < wr, then DB_TOKEN from user_id is used
                  delete:
                    param: "{s:table,i:id}"
                    result: b
                    signal: recchng
                    access: wr
                    description: If access level < wr, then DB_TOKEN from user_id is used
                  list:
                    param: "{s:table,[s]|n:fields,i|n:ids_above,i|n:limit}"
                    result: "[{s|i|b|t|n}]"
                    access: rd
                  query:
                    param: "[s:query,{s|i|b|t|n}:params]"
                    result: "{{s:name}:fields,[[s|i|b|t|n]]:rows}"
                    access: rd
                  exec:
                    param: "[s:query,{s|i|b|t|n}:params]"
                    result: "{i:rows_affected,i|n:insert_id}"
                    access: wr
                  transaction:
                    param: "[s:query,[[s|i|b|t|n]]:params]"
                    result: n
                    access: wr
```

