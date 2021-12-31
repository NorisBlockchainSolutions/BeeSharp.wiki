## WARNING: Serialization is still WIP! DO NOT USE WITH PRODUCTION ACCOUNTS!

Since we already have an (old) post, we can vote on it to test BeeSharp's serialization capabilities.

We first need an instance of BroadcastTransaction:

```
var broadcastTransaction = await condenserAdapter.GetBroadcastTransactionAsync();
```

We can then broadcast a transaction to the blockchain (using a valid privateKey of an existing account):

```
var response = await broadcastTransaction.CondenserApiBroadcastTransaction(
    new[]
    {
        new BroadcastOpVoteModel("accountname", "nbs.gmbh", "hello-world", 10000)
    },
    new []{privateKey});

Console.WriteLine("Response: " + response.RawResponse);
```

That's it for basic BeeSharp usage!