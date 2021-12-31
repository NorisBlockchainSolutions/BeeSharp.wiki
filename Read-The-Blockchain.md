# Read the blockchain

Now that we created our ICondenserAdapter instance, we can start interacting with the blockchain!

## Reading a Block from Hive

To read blocks from hive, we first need a block number that we want to read.

```plaintext
var condenserAdapter = GetCondenserAdapter();
var condenser = await condenserAdapter.GetCondenserAsync();

var dynamicGlobalProperties = await condenser.GetCondenserApiCallResultAsync(
    new CondenserApiGetDynamicGlobalProperties());

Console.WriteLine("BlockNumber: " + dynamicGlobalProperties.LastIrreversibleBlockNum.Value);
```

Next, we can use that information to get the actual block's content (using Blocknumber 57286840 in this example):

```plaintext
var block = await condenser.GetCondenserApiCallResultAsync(
    new CondenserApiGetBlock(57286840));

Console.WriteLine("BlockId: " + block.BlockId);
Console.WriteLine("Number of Transactions: " + block.Transactions.Length);
```

Cool, but there are so many transactions (92) in that one block! We only care about transactions of a specific type, though, so lets filter the results:

```plaintext
var commentOperations = block.Transactions
    .Where(t => t.Operation.Length == 1 && 
                t.Operation[0].Operation is BroadcastOpCommentModel)
    .Select(t => (BroadcastOpCommentModel)t.Operation[0].Operation);

Console.WriteLine("Number of comment operations: " + commentOperations.Count());
```

Only two comments in that transaction. Of course, this block wasn't picked by mistake, it contains our company introduction post. Let's filter that one out:

```plaintext
var introductionPost = commentOperations
    .Where(c => c.Author == "nbs.gmbh");

Console.WriteLine("Author: " + introductionPost.First().Author);
Console.WriteLine("PermLink: " + introductionPost.First().PermLink);
Console.WriteLine("Body start: " + introductionPost.First().Body[0..100]);
```

As you can see, interacting with hive is pretty strait forward (since BeeSharp is statically typed and models all content, your IDE should be able to help you a lot here when writing your own code).

Continue to the next episode [Key Management](GetStarted/KeyManagement)