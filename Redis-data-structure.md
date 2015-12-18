# Introduction

RTPEngine uses Redis to persist the sessions that it works with. Upon loading the information from this keyspace, a properly configured rtpengine will be able to recreate and serve the previously saved sessions.

# Redis data structure overview 

This section should explain how the redis data is stored in database and how the content is linked together.

![](https://github.com/sipwise/rtpengine/blob/master/utils/images/RTPengine-Redis-DB-Model.jpg)

When querying the database manually, the 1st key one should consider is the **key calls**. This key holds a set values which are all Call-IDs representing currently ongoing _sessions_ on the rtpengine (e.g. compare to _rtpengine-ctl list sessions_ output).    
All those values suite as subsequent keys to retrieve more detailed information about the call. This can be done, as a Call-ID can be considered as unique.  
Taking a closer look at the values of a **key <Call-ID>**  reveals more details about the call. Some of those values can be processed directly by the application, e.g. the values _created_, _tos_ or _created_from_addr_. More precisely, these values are used to fill rtpengines internal structure *struct call* (see _call.h_). Other values just suite as part of subsequent keys to retrieve even more information. Lets for example consider the value _num_sfds_. The number _4_ indicates, that there are 4 _sfds_. The corresponding keys are created by prefixing the Call-ID with **sfd-** and **stream_sfds** and suffixing it with **-X**, where X is a number between 0 and 3. The newly acquired keys give access to more details about the call and can be consumed directly by the application.  
For _num_streams_, _num_medias_, _num_tags_ and _num_maps_ this works accordingly.

# Redis database <> rtpengine structures  

Some Redis data structures have close equivalents in the structures that rtpengine works with internally (call.h):

call-$callid = struct call  
sfd-$callid-$num = struct stream_sfd  
stream-$callid-$num = struct packet_stream  
media-$callid-$num = struct call_media  
map-$callid-$num = struct endpoint_map  
tag-$callid-$num = tags refered to in the code  

Other Redis data structures are there for grouping and linking structures: calls, stream_sfds-, medias-, streams- etc

# Redis queries:

Use the following commands to make Redis queries:  

for SETs (e.g. calls): **smembers**  call;  
for LISTs (e.g. other_tags): **lrange** other_tags-1-16884@192.168.1.30-0 **0 -1**  
for HASHes (e.g media-): **hgetall**  media-1-16884@192.168.1.30-0  