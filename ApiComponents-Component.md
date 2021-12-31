ApiComponents contains models and components specific to certain hive Apis. It is subdivided into two different areas:

* ApiModels, containing serialization components and models of Json elements
* Condenser, containing components for interacting with CondenserApi

# ApiModels

ApiModels models and (de-)serializes Json models sent or received from an ApiNode request.

## BroadcastOps

ApiComponents > ApiModels > BroadcastOps contains models for each BroadcastOp and VirtualOp, as well as a selection of CustomJson and community operation models.

Binary serialization and serializer of BroadcastOp's can be found in ApiComponents > ApiModels > BroadcastOps > Serializable,Serializer respectively. For more information about binary serialization, see FIXME.

## CondenserApi

ApiComponents > ApiModels > CondenserApi contains all calls that CondenserApi supports. They have to implement the ICondenserApiCall interface to be used in a CondenserApiCall (see ApiComponents > Condenser > CondenserCall)

## JsonConverter

ApiComponents > ApiModels > JsonConverter contains all elements necessary for Json (de-)serialization. This includes specific converters, directors and attributes.

For more information on Json (de-)serialization, see FIXME.

# Condenser

Condenser contains components that are required (in combination with ApiCall) to interact with the Condenser Appbase Api component (defined [here](https://developers.hive.io/apidefinitions/#apidefinitions-condenser-api)).

The separation from ApiCall is done to allow support for different Appbase Api's to be added in the future.

The core logic for calling Condenser Api is through CondenserCall (ApiComponents > Condenser > CondenserCall).

Erroneous responses are also handled here (modelled inside ApiComponents > Condenser > ErrorResponse).

Condenser also contains abstractions for binary serialization, as well as the TransactionSerializer for serializing the finished transaction (ApiComponents > Condenser > Serialization). For more information about binary serialization, see FIXME.