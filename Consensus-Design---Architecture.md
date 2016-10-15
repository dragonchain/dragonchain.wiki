### Original Notes

John Roets - December 13, 2015

1. Validate, approve, sign all local transactions in current block
2. Send signed new local block to all subscribing nodes
3. Receive all foreign blocks (some new, some old) (old are from nodes >1 connection distant)
4. Add node information/ID to network path in the message.
5. Sign any/all received foreign blocks *which are below required verification threshold (and/or that this node has agreed to act as validation/notary).
6. Send signed foreign blocks (info about which blocks + sig [verification info] + appended path info + transaction invalidity info).

Notary/audit nodes gather and sign block sets once the verification threshold has been met (threshold to be determined by configurable rules logic, based upon validation count and signer diversity information).   

Every block will eventually contain proper signed information from all nodes.

###Where to do non-owner validation (enterprise governance)?

&nbsp;&nbsp;&nbsp;&nbsp;Assumption is that validation will occur in step 3 above, prior to signing foreign transactions (will be a subset of all transactions, based upon subscribed/registered agreement between node connection managers).

### What to do with invalid txs? (maybe validity can be determined differently for each division/segment)?

&nbsp;&nbsp;&nbsp;&nbsp;System will allow vote up/down on validity of tx, rather than passive non-signature. Audit/notary nodes will use these counts to determine consensus - then to rearrange and sign valid sets. Implementation possible: optional extra info in signature pointing to invalid transactions.

&nbsp;&nbsp;&nbsp;&nbsp;A node will not sign invalid foreign txs, and yet they stay in the block, only signed by the owner (not as valuable as valid tx signed by more nodes), thus signing subset of the foreign block.

###Potentially, groups can make agreements to validate and sign only certain of each other's txs.

###If data is coming in too late, node can make (or request) new connection nearer to the source by determining a lowest latency node in the path of the slow block with which to make that connection.

&nbsp;&nbsp;&nbsp;&nbsp;As blocks are moving through the network, the message will contain network path information (in messages - is this persisted short term in the system?).

&nbsp;&nbsp;&nbsp;&nbsp;This information may be used by the node's connection manager to determine a shorter or better path to the transaction source.

&nbsp;&nbsp;&nbsp;&nbsp;Node connection manager could potentially bid on connection to primary, secondary, etc. nodes. This should be enabled in the connection request as an optional field.

###On verification send, is it a single message with info from multiple blocks (grouped and signed separately), or separate messages per block info?

&nbsp;&nbsp;&nbsp;&nbsp;Assume separate message for each foreign block received in order to avoid timing complexities.