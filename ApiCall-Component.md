ApiCall contains components for connecting to nodes and managing available nodes.

The central entrypoint for all api interactions is the ApiCallManager (ApiCall > ApiCallManager), which is built using the ApiCallManagerFactory (ApiCall > ApiCallManagerFactory).

ApiCall can be further subdivided into node ranking and webcalls.

# Node Ranking

When given a list of multiple trusted nodes, BeeSharp tries to optimize connection speed while distributing workload onto multiple ApiNodes.

It is recommended to re-rank all ApiNodes every 5-10 minutes using UpdateApiNodeRankingAsync (ApiCall > ApiNodeRanking > ApiNodeRankingManager).

In case the ApiNode list ever runs empty, check if your device is still connected to the web, then re-run RunInitialApiNodeRankingAsync.

The nodes need to be kept inside a sorted dictionary (ApiCall > ApiNodeRanking > BenchmarkSingleApiNode > ThreadSafeSortedDictionary > ISortedDictionary) with according thread locks.

## RunInitialApiNodeRanking vs. UpdateApiNodeRanking

The difference between RunInitialApiNodeRankingAsync and UpdateApiNodeRankingAsync is that the first one will only wait until the first entry is added before returning, while the latter will rank all entries (until the configured ApiNodeRankingManagerContext > Timeout is reached) and then return. When running UpdateInitialApiNodeRanking, the current ApiNodeRanking sorted dictionary is kept until the new one is finished, so it can replace the old one.

## Benchmarking

BeeSharp will Benchmark all nodes given on first start, using RunInitialApiNodeRanking (ApiCall > ApiNodeRanking > ApiNodeRankingManager). To avoid long start times, initialization will continue after the first ApiNode is added to the sorted dictionary (the ranking of other nodes will continue in the background, adding nodes gradually to the dictionary).

Benchmarking is done by requesting the HardForkVersion from each ApiNode and measuring the time it takes (latency). The ApiNodes are then ranked by their latency in the sorted dictionary.

## Choosing an ApiNode from ranking

There are two configuration parameters that tune the ApiNode choice.

* MaxApiNodeLatencyContext > SingleRequestMeasuringLimit (SRML)
* MaxApiNodeLatencyContext > SingleRequestMaxLatencyIncrease (SRMLI)

On first occurence, the fastest ApiNode (smallest latency) will be chosen. When creating heavy workload however, BeeSharp will distribute the requests to multiple ApiNodes to reduce workload on single nodes.

When using GetApiUrlAsync (ApiCall > ApiUrlForSingleRequest > SingleApiUrlHandler) it will calculate the maximum ApiNode lantency allowed, then create a list of all nodes whose latency is <= that maximum latency. It will then select a random entry from that list.

The maximum ApiNode latency allowed is calculated in GetMaxApiNodeLatency (ApiCall > ApiUrlForSingleRequest > MaximumAllowedLatency > MaxApiNodeLatencyManager).

It starts with the smallest latency known (the latency of the first ranked ApiNode). If there are multiple requests within a timeframe of SRML, it will increase the maximum allowed latency by SRMLI for each request after the first. The maximum allowed latency is reset to the smallest latency known after the timeframe passes.

## Error Handling

When requesting content from an ApiNode, two different types of errors can occur: Connection errors and ApiNode/Client errors.

There are two configuration parameters that tune the behavior on errors:

* CondenserCallContext > MaxConnectionRetries
* CondenserCallContext > MaxRequestRetries

### Connection errors

When BeeSharp is unable to connect, a TimeoutException is thrown. To avoid service interruption from single node failure, BeeSharp will try to reach MaxConnectionRetries ApiNodes (and unrank unreachable ApiNodes) before giving up and throwing the TimeoutException (see PostApiCallAsync in ApiCall > ApiCallManager).

Similarly, when ApiNodes return an error, BeeSharp will unrank and retry MaxReqestRetries different ApiNodes until assuming, that the error lies within the request, elevating the exception to the user (see GetCondenserApiCallResultAsync in ApiComponents > Condenser > CondenserCall).

# Webcalls

To interact with a REST ApiNode, BeeSharp needs to use a webclient that provides GET, and POST methods.

BeeSharp currently uses System.Net.Http.HttpClient (Root > HttpClient > HttpClientFactory/-Proxy) to fulfill this task. The WebClientAdapter (ApiCall > ApiWebCalls > WebClientAdapter) is then used to connect the HttpClient with the ApiCallManager (ApiCall > ApiCallManager), that provides access to REST GET/POST methods.