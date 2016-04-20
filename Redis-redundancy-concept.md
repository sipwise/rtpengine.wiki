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