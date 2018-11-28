# [prestige_irc.connection](https://github.com/avahe-kellenberger/prestige_irc/blob/master/prestige_irc/connection.py)

| **Classes** |
--------------|
| [Connection](https://github.com/avahe-kellenberger/prestige_irc/wiki/prestige_irc.connection#class-connection)
| [MessageListener](https://github.com/avahe-kellenberger/prestige_irc/wiki/prestige_irc.connection#class-message-listener)

# Class: [Connection](https://github.com/avahe-kellenberger/prestige_irc/blob/master/prestige_irc/connection.py#L5)

**A class for basic generic connectivity.**

## Functions

| **Link** | **Description** |
--------------|--------------|
| [connect](https://github.com/avahe-kellenberger/prestige_irc/wiki/prestige_irc.connection#connectionconnect) | Connect to a server.
| [connect_socket]() | Connect to a server using the given socket.
| [disconnect]() | Disconnects from the server.
| [is_connection_alive]() | Checks if connection is still live.
| [send_data]() | Sends bytes across the connection.
| [send]() | Helper function; sends a string across the connection as bytes.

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
| timeout | int\|None | The number of seconds to wait to stop attempting to connect if a connection has not yet been made. Default value is None.

**Returns:**

| Type | Description |
|:----:|-------------|
| bool | If the connection was successfully established.











