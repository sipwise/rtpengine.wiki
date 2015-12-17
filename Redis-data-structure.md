# Introduction

RTPEngine uses Redis to persist the sessions that it works with. Upon loading the information from this keyspace, a properly configured rtpengine will be able to recreate and serve the previously saved sessions.

# Redis data structure overview 

As per Richard's summary comments in the code, this is the Redis structure:

SET: calls %s %s %s ...

HASH: call-$callid num_sfds %u num_streams %u num_medias %u num_tags %u num_maps %u

HASH: sfd-$callid-$num stream %u

HASH: stream-$callid-$num media %u sfd %u rtp_sink %u rtcp_sink %u rtcp_sibling %u  
LIST: stream_sfds-$callid-$num %u %u ...

HASH: tag-$callid-$num  
LIST: other_tags-$callid-$num %u %u ...  
LIST: medias-$callid-$num %u %u ...  

HASH: media-$callid-$num tag %u  
LIST: streams-$callid-$num %u %u ...  
LIST: maps-$callid-$num %u %u ...  

HASH: map-$callid-$num  
LIST: map_sfds-$callid-$num %u %u ...  

# Comments 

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