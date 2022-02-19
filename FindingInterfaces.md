# Finding interfaces

With the `KnxNetIPServerDiscoveryAgent` class, one can search for interfaces in the local IP network that allow communication to the KNX bus via KNXNetIP. Both, KNX Router and KNX Interface are supported.

### Basic searching

a basic search request code snippet would look like this:

```csharp
var finder = new KnxNetIPServerDiscoveryAgent();
await finder.DiscoverAsync();
foreach(var svc in finder.Servers)
    Console.Writeline($"Local IP: {svc.Key}, {svc.Value.DeviceInfoDIB.FriendlyName} - {svc.Value.ServiceEndpoint.Address} - {svc.Value.DeviceInfoDIB.IndividualAddress} - {BitConverter.ToString(svc.Value.DeviceInfoDIB.MAC)}"");
```

Alternatively you can register an event that is triggered each time a new interface resonds:

```csharp
var finder = new KnxNetIPServerDiscoveryAgent();
finder.ServerResponded += Finder_ServerResponded;
await finder.DiscoverAsync();
Console.WriteLine($"Interfaces found: {finder.Servers.Count}");

private void Finder_ServerResponded(object? sender, ServerRespondedEventArgs e)
{
    Console.WriteLine($"SearchResponse on {e.ReceivingEndpoint}: {e.Server.DeviceInfoDIB.FriendlyName} - {e.Server.ServiceEndpoint.Address} - {e.Server.DeviceInfoDIB.IndividualAddress} - {BitConverter.ToString(e.Server.DeviceInfoDIB.MAC)}");
    foreach(var family in e.Server.ServiceFamiliesDIB.ServiceFamilies)
    {
        Console.WriteLine($"    Family: {family.Family:x2} Version:{family.Version:x2}");
    }
}


```



For advanced search scenarios,  see the addtional variants od the `DiscoverAsync`methods in [KnxNetIPServerDiscoveryAgent](https://github.com/toolsfactory/Tiveria.Home.Knx/blob/main/docs/Tiveria.Home.Knx.IP.Connections/KnxNetIPServerDiscoveryAgent.md)


