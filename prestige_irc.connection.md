# [prestige_irc.connection](https://github.com/avahe-kellenberger/prestige_irc/blob/master/prestige_irc/connection.py)

| **Classes** |
--------------|
| [Connection](https://github.com/avahe-kellenberger/prestige_irc/wiki/prestige_irc.connection#class-connection)
| [MessageListener](https://github.com/avahe-kellenberger/prestige_irc/wiki/prestige_irc.connection#class-messagelistener)

# Class: [Connection](https://github.com/avahe-kellenberger/prestige_irc/blob/master/prestige_irc/connection.py#L5)

**A class for basic generic connectivity.**

## Functions

| **Link** | **Description** |
--------------|--------------|
| [__init__](https://github.com/avahe-kellenberger/prestige_irc/wiki/prestige_irc.connection#def-__init__) | Readies a connection to a server at a specific port, and keeps the connection alive.
| [connect](https://github.com/avahe-kellenberger/prestige_irc/wiki/prestige_irc.connection#def-connect) | Connect to a server.
| [connect_socket](https://github.com/avahe-kellenberger/prestige_irc/wiki/prestige_irc.connection#def-connect_socket) | Connect to a server using the given socket.
| [disconnect](https://github.com/avahe-kellenberger/prestige_irc/wiki/prestige_irc.connection#def-disconnect) | Disconnects from the server.
| [is_connection_alive](https://github.com/avahe-kellenberger/prestige_irc/wiki/prestige_irc.connection#def-is_connection_alive) | Checks if connection is still live.
| [send_data](https://github.com/avahe-kellenberger/prestige_irc/wiki/prestige_irc.connection#def-send_data) | Sends bytes across the connection.
| [send](https://github.com/avahe-kellenberger/prestige_irc/wiki/prestige_irc.connection#def-send) | Helper function; sends a string across the connection as bytes.
| [add_listener](https://github.com/avahe-kellenberger/prestige_irc/wiki/prestige_irc.connection#def-add_listener) | Adds a listener to the connection.
| [remove_listener](https://github.com/avahe-kellenberger/prestige_irc/wiki/prestige_irc.connection#def-remove_listener) | Removes a listener from the connection.
| [_process_data](https://github.com/avahe-kellenberger/prestige_irc/wiki/prestige_irc.connection#_def-process_data) | Processed the bytes received by the server.
| [__dispatch_listeners](https://github.com/avahe-kellenberger/prestige_irc/wiki/prestige_irc.connection#_def-_dispatch_listeners) | Dispatches the listeners waiting for the object
| [__listen](https://github.com/avahe-kellenberger/prestige_irc/wiki/prestige_irc.connection#_def-_listen) | Listens to incoming data from the socket.

***

### **_def \_\_init\_\__**

    Readies a connection to a server at a specific port, and keeps the connection alive.

```python
__init__(self)
```

***

### **_def connect_**

    Connect to a server.

```python
connect(self, ip_address, port, timeout=None)
```

| Parameter | Type | Description |
|-----------|:----:|-------------|
| ip_address | str | The IP address of the server.
| port | int | The port number to bind to.
| timeout | int\|None | The number of seconds to wait to stop attempting to connect if a connection has not yet been made. Default value is `None`.

**Returns:**

| Type | Description |
|:----:|-------------|
| bool | If the connection was successfully established.

***

### **_def connect\_socket_**

    Connect to a server using the given socket.

```python
connect_socket(self, sock, ip_address, port)
```

| Parameter | Type | Description |
|-----------|:----:|-------------|
| sock | socket | The unconnected socket with which to establish the connection.
| ip_address | str | The IP address of the server.
| port | int | The port number to bind to.

**Returns:**

| Type | Description |
|:----:|-------------|
| bool | If the connection was successfully established.

**Throws:**

| Type | Reason |
|:----:|-------------|
| socket.error | If a connection could not be made.


***

### **_def disconnect_**

    Disconnects from the server.

```python
disconnect(self)
```

**Returns:**

| Type | Description |
|:----:|-------------|
| bool | If the connection was successfully terminated.

***

### **_def is_connection_alive_**

    Checks if connection is still live.

```python
is_connection_alive(self)
```
**Returns:**

| Type | Description |
|:----:|-------------|
| bool | If the connection is currently connected.

***

### **_def send_data_**

    Sends bytes across the connection.

```python
send_data(self, data)
```

| Parameter | Type | Description |
|-----------|:----:|-------------|
| data | bytes | The bytes to send.

***

### **_def send_**

    Helper function; sends a string across the connection as bytes.

```python
send(self, message, crlf_ending=True)
```

| Parameter | Type | Description |
|-----------|:----:|-------------|
| message | str | The message to send across the connection.
| crlf_ending | bool | If the method should ensure the message ends with `CR-LF`. Default value is `True`.

***

### **_def add_listener_**

    Adds a listener to the connection.

```python
add_listener(self, listener)
```

| Parameter | Type | Description |
|-----------|:----:|-------------|
| listener |  | A function which accepts an object which is created from Connection._process_data(bytes), which is called each time data is received from the server.

***

### **_def remove_listener_**

    Removes a listener from the connection.

```python
remove_listener(self, listener)
```

| Parameter | Type | Description |
|-----------|:----:|-------------|
| listener |  | A function which accepts an object which is created from Connection._process_data(bytes), which is called each time data is received from the server.

***

### **_def \_process_data_**

    Processes the bytes received by the server.

```python
_process_data(self, data)
```

| Parameter | Type | Description |
|-----------|:----:|-------------|
| data | bytes | Processes the bytes received by the server.

**Returns:**

| Type | Description |
|:----:|-------------|
| object | An object used by the listeners.

***

### **_def \_\_dispatch_listeners_**

    Dispatches the listeners waiting for the object.

```python
__dispatch_listeners(self, obj)
```

| Parameter | Type | Description |
|-----------|:----:|-------------|
| obj | object | The object to send to the listeners.

***

### **_def \_\_listen_**

    Listens to incoming data from the socket.

```python
__listen(self, buffer_size=4096)
```

| Parameter | Type | Description |
|-----------|:----:|-------------|
| buffer_size | int | The number of bytes for the socket to receive. Default value is `4096`.

***

# Class: [MessageListener](https://github.com/avahe-kellenberger/prestige_irc/blob/master/prestige_irc/connection.py#L219)

**Listens for messages, and uses a filter to determine if the message should be accepted by the listener.**

**If the message should be accepted, the implementation should then call MessageListener.receive.**

## Functions

| **Link** | **Description** |
--------------|--------------|
| [__init__](https://github.com/avahe-kellenberger/prestige_irc/wiki/prestige_irc.connection#def-__init__-1) | Creates the listener.
| [accept](https://github.com/avahe-kellenberger/prestige_irc/wiki/prestige_irc.connection#def-accept) | Calls the `message_filter` parameter passed into the constructor.
| [receive](https://github.com/avahe-kellenberger/prestige_irc/wiki/prestige_irc.connection#def-receive) | Calls the `receive` parameter passed into the constructor.

***

### **_def \_\_init\_\__**

    Creates the listener.

```python
__init__(self, receive, message_filter=None)
```

| Parameter | Type | Description |
|-----------|:----:|-------------|
| receive | (Connection, object) -> None | A method which takes a message as a parameter. This should only be called after message_filter returns True.
| message_filter | (Connection, object\|None) -> bool | A method which takes a connection and a message as parameters, and returns if the message should be accepted or not. If the `message_filter` is `None`, all messages will be accepted and passed to `receive`. Default value of `message_filter` is `None`.

***

### **_def accept_**

    Calls the `message_filter` parameter passed into the constructor.

```python
accept(self, connection, message)
```

| Parameter | Type | Description |
|-----------|:----:|-------------|
| connection | Connection | The connection the message was sent over.
| message | object | The message received.

**Returns:**

| Type | Description |
|:----:|-------------|
| bool | If the message should be accepted.

***

### **_def receive_**

    Calls the `receive` parameter passed into the constructor.

```python
accept(self, connection, message)
```

| Parameter | Type | Description |
|-----------|:----:|-------------|
| connection | Connection | The connection the message was sent over.
| message | object | The message received.
