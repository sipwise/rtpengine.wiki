# **Concept Overview**
The below picture describes the redis redundancy proof of concept.

# **Configuration Overview**
Suppose starting from repo's `rtpengine/debian/ngcp-rtpengine-daemon.default` file.

### Must configure:
#### **rtpengine1**
```
INTERFACES="pub1/10.255.255.101 pub2/10.255.255.102 pub3/10.255.255.103"
REDIS=10.255.1.101:6379
REDIS_DB=1
REDIS_WRITE=10.255.1.200:6379
REDIS_WRITE_DB=1
SUBSCRIBE_KEYSPACES="2 3"
```

#### **rtpengine2**
```
INTERFACES="pub2/10.255.255.102 pub3/10.255.255.103 pub1/10.255.255.101"
REDIS=10.255.1.102:6379
REDIS_DB=2
REDIS_WRITE=10.255.1.200:6379
REDIS_WRITE_DB=2
SUBSCRIBE_KEYSPACES="3 1"
```

#### **rtpengine3**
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

The first `"pub/IP"` in the INTERFACES list is used to bind **OWN** calls (calls created via offer()/answer()). The next `"pub/IP"` in the INTERFACES list are used to bind **FOREIGN** calls (calls created via redis notifications), for redundancy.

To make sure the configuration for the redundancy concept is in place, suppose one OWN call comes to each of the rtpengine1/2/3. Upon `rtpengine-ctl list numsessions` one should get the following output:
```
Current sessions own: 1
Current sessions foreign: 2
Current sessions total: 3
```

# **Implementation Overview**
The main implementation idea of this rtpengine feature is based on redis keyspace notifications: [1]

Added implementation parts:
- redis_notify_loop thread:
 - alloc/free `struct redis *redis_notify` and libevent `struct event_base *redis_notify_event_base`
 - attaches the libevent notifications callback `onRedisNotification()`
 - subscribes to notifications for given redis kespaces (redis database numbers)
 - dispatches the event base which makes the tread block
 - upon redis connection lost, the thread unblocks and constantly checks redis connection by pinging it (1 second) until connection re-established and event base is dispatched again
- onRedisNotification() callback:
  - parses the received keyspace notification data and extracts the callid
  - creates a new call on SADD notifications (if the callid is not already found)
  - destroys the call on DEL notifications (if the callid is found)
- ksadd/ksrm/kslist: CLI commands that subscribe/unsubscribe/list keyspaces
- terminate all/own/foreign: CLI commands that destroys all/own/foreign calls
- list all/own/foreign: CLI commands that lists all/own/foreign calls
- SUBSCRIBE_KEYSPACES: rtpengine configuration parameter that sets the redis keyspace list to subscribe to
- FINAL_TIMEOUT: rtpengine configuration parameter that sets the number of seconds after ALL calls are destroyed no matter what.


There are two types of rtpengine machines in this redundancy concept:
- active machines:
 - create new calls via offer()/answer(), which cause a update-delete-update for the call in the own redis keyspace (REDIS_DB) which cause an SADD-DEL-SADD notifications sent to the passive machines; the calls are counted as OWN calls
 - delete calls via delete(), which cause a delete for the call in the onw redis keyspace (REDIS_DB) which cause an DEL notifications sent to the passive machines;
- passive(backup) machines:
 - create new calls via SADD notifications, which cause a `redis_call_create()` for the call which callid found in notification; the calls are counted as FOREIGN calls
 - delete calls via DEL notifications, which cause a `call_destroy()` for the callid found in notification


[1] http://redis.io/topics/notifications