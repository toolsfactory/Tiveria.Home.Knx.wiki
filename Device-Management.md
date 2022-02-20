For advanced usecases, the `ManagementClient` allows interacting with an individual device. The class allows reading and writing properties, propertydescriptions, memory and more.

## Connecting
The `ManagementClient` class makes use of an already established connection to the Knx bus and on top then connects to an idividual device.
``` csharp
var Con = new TunnelingConnectionBuilder(IPAddress.Parse("192.168.2.100"), IPAddress.Parse("192.168.2.150")).Build();
await Con.ConnectAsync();
var mngt = new TunnelingManagementClient(Con, IndividualAddress.Parse("1.1.3"));
await mngt.ConnectAsync();
```

### Interacting with the device
``` csharp
var desc = await mngt.ReadDeviceDescriptorAsync();
Console.WriteLine("* Device Descriptor read: {0}", desc != null ? BitConverter.ToString(desc) : "none");
Console.WriteLine("Reading property description (APDULength).");
var propdesc = await mngt.ReadPropertyDescriptionAsync(0, 56);
if (propdesc != null)
    Console.WriteLine($"* Type: {propdesc.PropertyType}, Writeable: {propdesc.WriteEnabled}, WriteLevel: {propdesc.WriteLevel}, ReadLevel: {propdesc.ReadLevel}");
else
    Console.WriteLine("* Null returned");
Console.WriteLine("Reading Memory.");
var mem = await mngt.ReadMemoryAsync(0x170, 12);
Console.WriteLine("* Memory read: {0}", mem != null ? BitConverter.ToString(mem) : "none");
```