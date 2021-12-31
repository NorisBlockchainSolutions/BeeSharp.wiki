# Key Management

BeeSharp contains different abstractions to make key management as easy as possible.

In this tutorial, we will create a new keypair and test some features one can do with them.

Note, that the keys are not linked to any existing account (and should of course not be used for any real account either).

We start by creating a new keypair:

```
var privateKeyFactory = await condenserAdapter.GetPrivateKeyFactoryAsync();

var privateKey = privateKeyFactory.Create();

Console.WriteLine("Wif: " + privateKey.GetPrivateKeyWif());
Console.WriteLine("PublicKey: " + privateKey.GetPublicKey().GetBase58Encoded());
```

We can also import an existing public/private key by their string representations:

```
var newPrivateKey = privateKeyFactory.Create(privateKey.GetPrivateKeyWif());
Console.WriteLine("Wif: " + newPrivateKey.GetPrivateKeyWif());

var publicKeyFactory = await condenserAdapter.GetPublicKeyFactoryAsync();
var newPublicKey = publicKeyFactory.Create(privateKey.GetPublicKey().GetBase58Encoded());
Console.WriteLine("PublicKey: " + newPublicKey.GetBase58Encoded());
```

Continue to the next part: [Broadcasting To Blockchain](./Broadcasting-To-Blockchain)