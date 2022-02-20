The Tiveria.Home.Knx.IP package supports both tunneling and routing connections. Depending on the scenario and the available Knx Interface you have to choose the right connection class.
All connection classes implement the [IKnxNetIPConnection](https://github.com/toolsfactory/Tiveria.Home.Knx/blob/main/docs/Tiveria.Home.Knx.IP/IKnxNetIPConnection.md) interface which is derived from the [Tiveria.Home.Knx.IKnxClient](https://github.com/toolsfactory/Tiveria.Home.Knx/blob/main/docs/Tiveria.Home.Knx/IKnxClient.md) interface.

## Tunneling Connection

The `TunnelingConnection` class is used to establish a tunneling connection the the Knx Bus via a Knx interface.

### Configuration

To create and configure the connection instance, the `TunnelingConnectionBuilder` is the prefered method
```csharp
var connection = new TunnelingConnectionBuilder(LocalIPAddress, GatewayIPAddress)
	.WithSendRepeats(3)
	.WithLogger(_loggerFactory.CreateLogger<TunnelingConnection>())
	.Build();
```
### Connecting

After the connection instance has been created, you can connect to the Knx bus via the `ConnectAsync`method:
```csharp
await connection.ConnectAsync();
```
In case the connection could not be established, a `KnxConnectionException` is thrown.

## Router Connection

Besides tunneling also routing connections can be created using the `RoutingConnection`class.

### Configuration
At the moment, the `RoutingConnection` class doesn't yet support configuration through a builder class.
```csharp
connection = new IP.Connections.RoutingConnection((new IPEndPoint(Program.LocalIPAddress, KnxNetIPConstants.DefaultPort));
```

### Connecting
After the connection instance has been created, you can connect to the Knx bus via the `ConnectAsync`method:
```csharp
await connection.ConnectAsync();
```
In case the connection could not be established, a `KnxConnectionException` is thrown.


## Common events and methods

### Events
All connection classes support the following events:
* `Connected` triggered when a connection was sucessfully established
* `DisConnected` triggered when the connection to the Knx interface was closed
* `ConnectionStateChanged`triggered when the state of the connection changed
* `CemiReceived` triggered when data in the Knx cEMI format was received
* `DataReceived` triggered for every Knx Message received indepenent if it is a cEMI frame or not

### Methods
To send data to the Knx bus, the following methods are available:
* `SendCemiAsync` sends a cEMI message to the bus. In case of a tunneling connection, the `Ack` is awaited.
* `SendServiceAsync`sends a more low level service frame to the bus. This should only be used with care and in rare cases.

## Full sample

Establishing a tunneling connection to a Knx interface and sending a GroupValueWrite to a GroupAddress
```csharp
var connection = new TunnelingConnectionBuilder(IPAddress.Parse("192.168.2.100"), IPAddress.Parse("192.168.2.150"))
	.WithSendRepeats(3)
	.Build();

await connection.ConnectAsync();

// manually create the cEMI message for a GrouValuepWrite of 0x01 to 4/0/0
var apdu = new Cemi.Apdu(Cemi.ApduType.GroupValue_Write, new byte[] { 0x01 });
var ctrl1 = new ControlField1();
var ctrl2 = new ControlField2(groupAddress: true);
// as we are sending, an apci, we can omit AdditionalFields, the source addess (has to be set to 0.0.0) and tpci
// Therefore, the simplified constructor can be used
var cemi = new Cemi.CemiLData(Cemi.MessageCode.LDATA_REQ, GroupAddress.Parse("4/0/0"), ctrl1, ctrl2, apdu);

await connection.SendCemiAsync(cemi);

connection.DisconnectAsync();

```