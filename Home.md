#Welcome to the Tiveria.Home.Knx wiki!

Api documentation can be found in the [docs folder](https://github.com/toolsfactory/Tiveria.Home.Knx/tree/main/docs)
* [Tiveria.Home.Knx](https://github.com/toolsfactory/Tiveria.Home.Knx/tree/main/docs/Tiveria.Home.Knx.md)
* [Tiveria.Home.Knx.IP](https://github.com/toolsfactory/Tiveria.Home.Knx/tree/main/docs/Tiveria.Home.Knx.IP.md)

## Finding interfaces

With the `KnxNetIPServerDiscoveryAgent` class, one can search for interfaces in the local IP network that allow communication to the KNX bus via KNXNetIP. Both, KNX Router and KNX Interface are supported.

### Basic searching

a basic search request code snippet would look like this:

```
            var finder = new KnxNetIPServerDiscoveryAgent();
            await finder.DiscoverAsync();
            foreach(var svc in finder.Servers)
                Console.Writeline($"Local IP: {svc.Key}, )

```

hello
