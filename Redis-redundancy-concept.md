# **Concept Overview**
The below picture describes the redis redundancy proof of concept.

...

In this redundancy concept rtpengine machines can act, at the same time, both as:
- **active** machine:
 - create calls via offer()/answer(), counted as **OWN** calls.
 - destroy calls either via delete(), TIMEOUT, SILENT_TIMEOUT, FINAL_TIMEOUT or cli commands
- **passive**(backup) machine
 - create new calls via SADD notifications, counted as **FOREIGN** calls.
 - destroy calls via DEL notifications, FINAL_TIMEOUT or cli commands

In this redundancy concept calls are either:
- **OWN** calls:
 - created via offer()/answer()
 - destroyed either via delete(), TIMEOUT, SILENT_TIMEOUT, FINAL_TIMEOUT or cli commands
- **FOREIGN** calls:
 - created via SADD notifications
 - destroyed either via DEL notifications, FINAL_TIMEOUT or cli commands

# **Configuration Overview**
Suppose starting from repo's `rtpengine/debian/ngcp-rtpengine-daemon.default` file.

### Must configure:
##### **rtpengine1**
```
INTERFACES="pub1/10.255.255.101 pub2/10.255.255.102 pub3/10.255.255.103"
REDIS=10.255.1.101:6379
REDIS_DB=1
REDIS_WRITE=10.255.1.200:6379
REDIS_WRITE_DB=1
SUBSCRIBE_KEYSPACES="2 3"
```

##### **rtpengine2**
```
INTERFACES="pub2/10.255.255.102 pub3/10.255.255.103 pub1/10.255.255.101"
REDIS=10.255.1.102:6379
REDIS_DB=2
REDIS_WRITE=10.255.1.200:6379
REDIS_WRITE_DB=2
SUBSCRIBE_KEYSPACES="3 1"
```

##### **rtpengine3**
```
INTERFACES="pub3/10.255.255.103 pub1/10.255.255.101 pub2/10.255.255.102"
REDIS=10.255.1.103:6379
REDIS_DB=3
REDIS_WRITE=10.255.1.200:6379
REDIS_WRITE_DB=3
SUBSCRIBE_KEYSPACES="1 2"
```

### Optional configure:
```
FINAL_TIMEOUT=10800
```

The `"pub"` prefixes are essential for this concept to work! (see README.md -i parameter, logical interfaces for more info).

The first `"pub/IP"` in the INTERFACES list is used to bind **OWN** calls (calls created via offer()/answer()). The next `"pub/IP"` in the INTERFACES list are used to bind **FOREIGN** calls (calls created via redis notifications), for redundancy.

To make sure the configuration for the redundancy concept is in place, suppose one OWN call comes to each of the rtpengine1/2/3. Upon `rtpengine-ctl list numsessions`, one should get the following output on all rtpengine1/2/3:
```
Current sessions own: 1
Current sessions foreign: 2
Current sessions total: 3
```

# **Implementation Overview**
The main implementation idea of this rtpengine feature is based on redis keyspace notifications: [1]

Added implementation parts:
- redis_notify_loop thread:
 - alloc/free `struct redis *redis_notify`, `struct redisAsyncContext *redis_notify_async_context` and libevent `struct event_base *redis_notify_event_base`
 - attaches the libevent event base to the async context
 - subscribes to notifications for given redis kespaces (redis database numbers) and registers the `onRedisNotification()` callback to be called upon received notifications.
 - dispatches the event base which makes the tread block
 - upon redis connection lost, the thread unblocks and constantly checks redis connection by pinging it (1 second); this is done until connection re-established and event base is dispatched again which makes the thread block again
- onRedisNotification() callback:
  - parses the received notification data and extracts keyspace number and callid
  - `redis_restore_call()` from redis keyspace number(database), on SADD notifications, if the callid is not already found in the hashtable of calls
  - `call_destroy()` on DEL notifications, if the callid is found in the hashtable of calls
- `rtpengine-ctl ksadd/ksrm/kslist`: CLI commands that subscribe/unsubscribe/list keyspaces. Upon ksrm, all the foreign calls are destroyed for that keyspace.
- `rtpengine-ctl terminate all/own/foreign`: CLI commands that destroys all/own/foreign calls
- `rtpengine-ctl list sessions all/own/foreign`: CLI commands that lists all/own/foreign calls
- SUBSCRIBE_KEYSPACES: rtpengine configuration parameter that sets the redis keyspace list to subscribe to
- FINAL_TIMEOUT: rtpengine configuration parameter that sets the number of seconds after ALL calls are destroyed no matter what.


The rtpengine machine can act, at the same time, both as:
- active machine:
 - create calls via offer()/answer(), counted as **OWN** calls. Upon new calls, `redis_update()` is called to make them persistent. This results in all other machines subscribed to this REDIS_DB to receive DEL-SADD notifications. Why?! In order to keep the database "clean" and to guarantee, that there are no old, outdated or incomplete values stored, `redis_update()` will first delete the REDIS_DB content(for that call) and then add it again, causing this DEL-SADD notifications.
 - destroy calls via delete(), which cause a `redis_delete()` for the call in the own redis keyspace (REDIS_DB). This results in all other machines subscribed to this REDIS_DB to receive DEL notifications.
- passive(backup) machine:
 - create calls via SADD notifications, counted as **FOREIGN** calls, which cause a `redis_call_create()` for the call with callid found in notifications.
 - destroy calls via DEL notifications, which cause a `call_destroy()` for the callid found in notifications.

The calls can are either:
- **OWN** calls: created via offer()/answer() and have `struct call c->foreign_call` set to 0
- **FOREIGN** calls: created via SADD notifications and have `struct call c->foreign_call` set to 1

[1] http://redis.io/topics/notifications