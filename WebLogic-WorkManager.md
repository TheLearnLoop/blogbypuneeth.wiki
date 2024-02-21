![image](https://github.com/TheLearnLoop/blogbypuneeth/assets/112457645/72245658-929b-46d5-973a-96ef3dc8fa7d)

Request comes to WLS via Socket -> It is then read by the Muxer -> then passed on to Execute queue where it is queued for execution -> which is then executed by the threads.

Listen port and Listen thread:
- waits for connection requests. 
- accepts the request. 
- hands the socket off to the muxer and returns to wait for the next request.

Network Channel:
- Network Channels allow additional ports to be defined and limit the protocols accepted.
- Traffic segregation

Socker Muxer:
- Software modules to read incoming requests on the server. 
- It handles requests for any supported protocol.
- It uses the first few bits to determine the protocol, request target and WM and then puts it on execute queue.
- Types:
o Java Non-Blocking IO (NIO) Muxer - NIOSocketMuxer (Default Recommended)
o Native Muxers - DevPollSocketMuxer, PosixSocketMuxer, NTSocketMuxer

WorkManager:
- there is a single priority-based execute queue in the server. 
- Incoming requests are assigned an internal priority based on the configuration of work managers you create to manage the work performed by your applications. (Token based – earlier it was continuous pooling)
- The server increases or decreases threads available for the execute queue depending on the demand from the various work-managers. 

WebLogic self-tuning thread pool threads pick the message from Execute queue and process the request.