# qxeventweb wiki!

## Deployment structure
* [SHV TREE yaml doc](https://silicon-heaven.gitlab.io/shvtree/master/tree.html#example-tree)
* [DB access config](https://github.com/fvacek/qxsql/wiki#accessconfig-json)
* [recchng](https://github.com/fvacek/qxsql/wiki#recchng)

```yaml
# QX tree definition
---
types:
  EventId: i
  EventOwner: s #QxEventWeb user login email
  Record: "{?}"
  DbAccess: "{{[s]}:tokens,{{{s}:tabkes,s:fallback}:access}:roles}"

nodes:
  QxSqlApi:
  - name: create
    param: "{s:table,{s|i|b|t|n}:record}"
    result: i
    signal: recchng
    access: wr
  - name: read
    param: "{s:table,i:id,{s}|n:fields}"
    result: "{s|i|b|t|n}|n"
    access: rd
  - name: update
    param: "{s:table,i:id,{s|i|b|t|n}:record}"
    result: b
    signal: recchng
    access: wr
  - name: delete
    param: "{s:table,i:id}"
    result: b
    signal: recchng
    access: wr
  - name: list
    param: "{s:table,[s]|n:fields,i|n:ids_above,i|n:limit}"
    result: "[{s|i|b|t|n}]"
    access: rd
    query:
    param: "[s:query,{s|i|b|t|n}:params]"
    result: "{{s:name}:fields,[[s|i|b|t|n]]:rows}"
    access: rd
  - name: exec
    param: "[s:query,{s|i|b|t|n}:params]"
    result: "{i:rows_affected,i|n:insert_id}"
    access: wr
    transaction:
    param: "[s:query,[[s|i|b|t|n]]:params]"
    result: n
    access: wr

  QxEventd:
   - name: getApiToken
     param: EventId
     result: ApiToken
     access: ssrv
     description: Enables admin to get API_TOKEN of event by event_id
   - name: createEvent
     param: EventOwner
     result: ApiToken
     access: wr
     signal: recchng
   - name: readEvent
     param: ApiToken
     result: Record
     access: rd
   - name: updateEvent
     param: [ApiToken,Record]
     result: b
     access: wr
     signal: recchng
   - name deleteEvent
     param: ApiToken
     result: b
     access: wr
     signal: recchng
   - name: openEvent
     param: EventId
     result: Record
     access: rd
   - name: eventList
     result: "[Record]"
     access: rd
     description: Records returned doesn't contain API_TOKEN

  EventCtl:
   - name: addLateEntry
     param: "{?}"
     result: i # new late entry ID
     access: wr

tree:
  qx:
    qxeventd: QxEventd
      sql: QxSqlApi
      eventctl:
        1: EventCtl
        4: EventCtl
    eventdb:
      1: QxSqlApi
      4: QxSqlApi
```

