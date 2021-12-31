Auth contains components for key management, signature creation and transaction building (note that only the interfaces for transaction building are present. For individual Api transaction building, see their component in ApiComponents, respectively).

# Key Management

Key Management manages the Ecdsa asymmetric keys required to create and verify signatures and account ownership in hive. Asymmetric means, that two keys exist: a public key that everyone knows can be used to verify signatures, while the private key can be used to create them and therefore proof ownership.

There are multiple components to key management: key creation, abstraction and

## Key Creation

An Ecdsa Keypair can be created using CreateKeyPair (Auth > ECKeyManagement > EcKeyCreator).

This creates an AsymmetricCipherKeyPair, which can then be used to create a EcdsaPrivateKey and EcdsaPublicKey instance to work with BeeSharp (EcdsaPublicKey can be calculated from EcdsaPrivateKey, but not vice versa).

Note, that an EcdsaPrivate/PublicKey instance can be created using Wif/Base58EncodedPublicKey using their factories respectively, if using an already existing key is required.

## Key Instances

Instead of using the AsymmetricCipherKeyPair or ECPrivate/PublicKeyParameters from BouncyCastle directly, two abstraction classes exist:

* EcdsaPrivateKey (Auth > ECKeyManagement > KeyProcessing > EcdsaPrivateKey)
* EcdsaPublicKey (Auth > ECKeyManagement > KeyProcessing > EcdsaPublicKey)

They can be created using their according factories in the same folder.

These abstractions exist, to group frequently used methods with the key data.

## Digest Calculation

A digest is a special hashed representation of data required for signature creation. Hive uses a SHA256-Digest.

Digests are calculated using the DigestCalculator (Auth > ECKeyManagement > DigestCalculator).

# Signature Creation

Signature creation is a challenging topic, best understood by practical examples. [Xeroc](https://hive.blog/steem/@xeroc/steem-transaction-signing-in-a-nutshell) wrote an excellent article about how signature creation and serialization works.

For more implementation details consult the source code at Auth > Signatures.

### RFC 6979 and MultiHMacDsaCalculator

Since this class seems kind of odd, let's explain what it is about.

First, not all signatures work. This is due to the double spending problem, where multiple valid signatures can be created from a message and an according signature (4 different variants, to be more precise). Hive solves this problem by only allowing one of those variants. We cannot know, what variant a created signature is, so we have to create signatures for a message again and again, until it has the proper format.

The RFC 6979 specifies a deterministic way to calculate k, a critical component of the signature creation equation.

The point of RFC 6979 is to calculate a k based on the message and the private key (as it can be seen on the parameters passed to the Init()-Method). Since it depends on the private key and the message, one need to know the private key to calculate k and since the messages vary, no two signatures for the same k are calculated.

There is a problem however with the implementation by BouncyCastle: before calculating k the parent method will call Init() to ensure it was set. This is a problem, since we need to pass the digest of the original message to the parent method without the counter added, or the signed message and message will differ.

That is why MultiHMacDsaCalculator was created: it stubs the Init()-Method and wraps the original Init()-Method into Init2(), so we can call it before calling GenerateSignature(digest) and it will not be overwritten by another Init() call.