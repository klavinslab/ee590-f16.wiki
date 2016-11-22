0. Build a server (call it data_server) that communicates in JSON that allows clients to connect and save arbitrary key:value pairs. The server should store information in a <tt>clients</tt> hash. The keys of the hash should be strings corresponding to the address of the client, which can be obtained via <tt>jsocket.address().address</tt>. The clients hash should eventually look like:

    ```javascript
    {
      IP_ADDRESS1: {  
       key1: { value: STRING|NUMBER|BOOLEAN, timestamp: UNIXTIME, received: UNIXTIME },
       key2: ...
      },
      IP_ADDRESS2: {  
       key1: { value: STRING|NUMBER|BOOLEAN, timestamp: UNIXTIME, received: UNIXTIME },
       key2: ...
      },
      ...
    }
    ```

    Here, the timestamp field (when the data was sent) and the received field (when the data was received) should be the result of <tt>Math.floor(new Date() / 1000)</tt>, which is how UNIX systems keep the time (the number of [milliseconds since Jan 1, 1970](http://www.epochconverter.com/)).

    The client should be able to send the following commands.

    **Handshake**
    ```javascript
    { "command": "ee590" }
    ```

    *Handshake Result Returned By Server*
    ```javascript
    { "result": "ok" }
    ```

    The server should return <tt>{ "error": "not yet acquainted" }</tt> to all other commands sent before a handshake command.

    <hr />

    **Put**
    ```javascript
    { "command": "put", "key": STRING, "value": STRING|NUMBER|BOOLEAN, "timestamp": UNIXTIME }
    ```
    
    *Put Result Returned By Server*
    ```javascript
    { "result": "ok" }
    ```

    The effect of the put command should be to create **or replace** the data for the given key for the given client. The server should return an error of the form <tt>{ "error": STRING }</tt> if the format of the the command is incorrect. For example, if the key is not a string, or the value is not a string, number or Boolean, or if the timestamp is missing or not a positive integer, etc.

    <hr />

    **Get (Three different forms)**
    ```javascript
    { "command": "get" }
    { "command": "get", "key": STRING }
    { "command": "get", "key": STRING, "host": STRING }
    ```

    *Get Result Returned By Server if key and host are not specified*
    ```javascript
    { "result": CLIENTS_HASH }
    ```

    where CLIENTS_HASH is the entire hash of data for all clients.

    *Get Result Returned By Server if key is specified, but host is not*
    ```javascript
    { "value": STRING|NUMBER|BOOLEAN, "timestamp": UNIXTIME, "received": UNIXTIME }
    ```

    which is the entry for the key for the requesting client. It should be the result of 
 
    ```javascript
    clients[socket.address().address][key]
    ```

    *Get Result Returned By Server if key and host are both specified*
    ```javascript
    { "value": STRING|NUMBER|BOOLEAN, "timestamp": UNIXTIME, "received": UNIXTIME }
    ```

    which is the entry for the key for the requested host. It should be the result of <tt>clients[host][key]</tt>. The server should return an error of the appropriate form if the command is not well formed, if there is no data for the given key, or if there is no data for the given host.

0. Make a client program called "save_cpu" that takes takes a hostname and port as command line arguments does the following:

    0. Figures out its cpu load as percentage of time in "user" mode averaged over all cores. This can be computed from the output of require('os').cpus().
    0. Connects to the server and does a handshake.
    0. Puts its cpu load using a key called "cpu load".
    0. Tests all forms of get to retrieve its cpu load, printing the results to the console.
    0. Exits

    Importantly, you should make sure not to advance to the next step in this sequence until a result is returned by the server for the previous step.

0. OPTIONAL: If you have access to another computer on your local area network, install your client on it and connect to your server so you can see if you can save data from multiple clients.

0. OPTIONAL: Fire up an AWS instance with Ubuntu on it, install node and your server, and tell us what the IP address of your server is on Slack!

