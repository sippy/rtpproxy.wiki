# RTPProxy command protocol

The RTPProxy uses a simple text base command protocol to manage streams,
and fetch information from the RTPProxy.

This protocol is used between SIP controllers (OpenSIPs, Kamailio, Sippy
B2BUA) to set up and tear down media sessions.

## Accessing the command channel manually

To explore the RTPP channel, you can communicate with a RTPProxy instance
either via the unix domain socket, or via a udp port. There are plenty of
tools to do this. The examples that follow use the netcat command
`nc`.

### Accessing RTPProxy command channel using socket

``` 
# echo V | nc -U /var/run/RTPProxy.sock 
20040170 
``` 

### Accessing RTPProxy command channel using udp port

This example assumes you have a running RTPProxy that was started with the
following flags: `RTPProxy -s udp:127.0.0.1:22222`

```
nc -u 127.0.0.1 22229
TOKEN V
TOKEN 20040107
```

The `TOKEN` string is important, and can be any alphanumeric string. It is
a transaction ID used to keep track of requests. If you are writing
a simple polling script to gather stats, then using a Unix timestamp
should suffice. If you are controlling RTPProxy from a call controller,
then you should make sure the `TOKEN` is unique for each request.

The following example uses the `date` command, and the `G` rtpp command to
fetch the `nesss_created` counter. 

```
# echo "$(date +%s) G nsess_created" |nc -u 127.0.0.1 22229
1447371704 60335158
#
```

This example shows RTPProxy has created 6,033,5158 sessions in its
lifetime.


# Commands


## V

Returns the base RTPP protocol capability level.

### VF `protocol version`

Returns 0 for unsupported, 1 for supported.

#### Example of VF where protocol is supported

```
echo "VF 20150617" | nc -U /var/run/rtpproxy.sock
1
```

#### Example of VF where protocol is unsupported

```
echo "VF 20200617" | nc -U /var/run/rtpproxy.sock
1
```

## Delete active session

`D[w] callid from_tag [to_tag]`;

Delete an active session. Typically used for Bye/Cancel/Error scenario from
upstream controller.

The `w` option stands for weak.

### Delete example

The following example sets up a session, and then deletes it.

```
echo "U 123@abc 10.0.0.1 5000 xyz" | nc -U /var/run/rtpproxy.sock
36018
echo "D 123@abc xyz" | nc -U /var/run/rtpproxy.sock
0
```

This example attempts to delete a session that does not exist, and an error
code is returned.

```
echo "D dev@null this_tag_doesnt_exist" | nc -U /var/run/rtpproxy.sock
E50
```


##  Fetching Stats

`G [stat_name1 [stat_name2 [stat_name3 ...[stat_nameN]]]]`

Get one or more stat counter by name.

### Stats Example

The following example gets two stats, `nsess_created` and `nsess_destroyed`.
The results are returned on a single line, separated by a space, in the same
order as the command specified.

```
# echo "G nsess_created nsess_destroyed" |nc -U /var/run/rtpproxy1.sock
60292534 60292341
```

### Stat names

__TODO Update with new stat counters__

- `nsess_created` Number of RTP sessions created 
- `nsess_destroyed` Number of RTP sessions destroyed 
- `nsess_complete` Number of RTP sessions fully setup 
- `nsess_nortp` Number of sessions that had no RTP neither in nor out
- `nsess_owrtp` Number of sessions that had one-way RTP only 
- `nsess_nortcp` Number of sessions that had no RTCP neither in nor out
- `nsess_owrtcp` Number of sessions that had one-way RTCP only
- `nplrs_created` Number of RTP players created
- `nplrs_destroyed` Number of RTP players destroyed
- `npkts_rcvd` Total number of RTP/RTPC packets received
- `npkts_played` Total number of RTP packets locally generated (played out)
- `npkts_relayed` Total number of RTP/RTPC packets relayed
- `npkts_resized` Total number of RTP packets resized (re-packetized)
- `npkts_discard` Total number of RTP/RTPC packets discarded 
- `total_duration` Cumulative duration of all sessions 
- `ncmds_rcvd` Total number of control commands received 
- `ncmds_succd` Total number of control commands successfully processed 
- `ncmds_errs` Total number of control commands ended up with an error 
- `ncmds_repld` Total number of control commands that had a reply generated


## Get info summary 

*Deprecated, use `G` instead*

`I[b]`

Returns a summary of sessions and packets.

### Example

```
# echo "I" |nc -U /var/run/rtpproxy.sock
sessions created: 60293495
active sessions: 217
active streams: 403
packets received: 341220205706
packets transmitted: 348306157118
```


## Play/Inject audio into media stream 

'P[n] callid pname codecs from_tag [to_tag]'


## Query session 

`Q call_id from_tag [to_tag]`

### Query Example 

This example first creates a session, so we have something to query, then
it queries for the session using the `call_id` and `from_tag`.

```
# echo "U 123@abc 10.0.0.1 5000 xyz" | nc -U /var/run/rtpproxy.sock
57796
# echo "Q 123@abc xyz" | nc -U /var/run/rtpproxy.sock
42 0 0 0 0
```


### Create/Update a session

The U command is used to either create or update a session. This command
is idempotent.

*TODO*

### Create/Update example

```
echo "U 123@abc 10.0.0.1 5000 xyz" | nc -U /var/run/rtpproxy.sock 
55040
``` 
