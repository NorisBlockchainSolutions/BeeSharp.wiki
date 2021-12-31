# Getting Started

BeeSharp is built using a design strategy called dependency inversion.

This requires you to first assemble BeeSharp before actual usage.

But don't worry, assembling BeeSharp is easy!

For starters, use the BeeSharpDefaultInitializer project (Just include it to your solution. Requires additional modification for usage with BeeSharp.HiveEngine, instructions can be found in the BeeSharp.HiveEngine README file).

Now you can create an instance of BeeSharpDefaultInitializer > CondenserAdapter providing according configuration parameters.

## Configuring BeeSharp

BeeSharp has multiple configuration parameters that can fine-tune it's behavior when interacting with Api Nodes.

* MaxConnectionRetries (default 2): Defines how many different Api Nodes BeeSharp tries on connection errors until giving up and escalating to the user.
* WebRequestTimeout (default 20): Defines how many seconds an Api Node has to respond until a timeout occurs. For regular web requests.
* MaxRequestRetries (default 2): Defines how many different Api Nodes BeeSharp tries to receive a successful response from until giving up ad escalating to the user.
* ApiNodeUrls: Defines a list of all trusted Api Node url's.
* NodeRankingTimeout (default 5): Defines how many seconds an Api Node has to respond to the request send on Api Node ranking, until a timeout occurs. For Api Node ranking.
* SingleRequestMeasuringLimit (default 5000) and SingleRequestMaxLatencyIncrease (default 10): see [here](./Components/ApiCall#choosing-an-apinode-from-ranking).
* WifPrefix (default 80): Defines how private keys in Wif representation are prefixed.
* ChainPrefix (default STM): Defines how public keys in base58-encoded representation are prefixed.
* ChainId (default beeab0de00000000000000000000000000000000000000000000000000000000): Defines which blockchain to use.
* Assemblies: Defines additional assemblies that shall be included by BeeSharp. Used for extending BeeSharp.
* ContainerCreationConnectionDelay (default 600): Defines the delay in milliseconds in between different operations upon instance creation that connect to an Api Node.

Lets apply that now and create a method that builds us a CondenserAdapter:

```plaintext
private ICondenserAdapter? _condenserAdapter = null;
private ICondenserAdapter GetCondenserAdapter()
{
    if (_condenserAdapter is not null) return _condenserAdapter;

    return new CondenserAdapter(new (
        2,
        20,
        2,
        new[]
        {
            "https://anyx.io",
            "https://api.hive.blog",
            "https://api.pharesim.me",
            "https://api.openhive.network"
        },
        5,
        5000, 10,
        "80",
        "STM",
        "beeab0de00000000000000000000000000000000000000000000000000000000",
        Array.Empty<string>(),
        600
    ));
}
```

For the next part of the Getting started series, see [Read the blockchain](./Read-The-Blockchain)

# For developers
There is more information on developing BeeSharp:
* [Components Overview](./Components-Overview) for additional information about BeeSharp components and internal structure
* [Debugging BeeSharp](./Debugging-BeeSharp) for additional debug information from BeeSharp
* [Extending BeeSharp](./Extending-BeeSharp) for creating your own BeeSharp extensions