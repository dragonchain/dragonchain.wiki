1. Individual transactions are secured by Public-key Cryptography

   * Authentication: Transactions are authenticated by asymmetric cryptography, wherein a user may authenticate a transaction by cryptographically signing it with their private key. A malicious party can't masquerade as someone else and sign a transaction on their behalf. All information in the transaction is safe, as the private key is held only by the user.

   * Non-repudiation: Participants can't claim that the transaction did not happen after the fact. A transaction on the blockchain can represent proof that an event occurred at a point in time, and that all involved parties corroborated on that fact at that time.
Integrity: transactions can't be modified after the fact.

2. Once created, transactions are entered into the transaction pool for verification.
   * Verification consists of multiple phases.
  Nodes “approve” any transactions that are owned by their business unit (or segment).
  Nodes “validate” all transactions in a block that are owned by other parties.
3. Zero or more transactions are aggregated into a "block".
   * A block has a start and end time associated with it.
   * A block verifies one or more transactions.
  Each block contains a link to the previous valid block, allowing us to traverse the full history of all recorded       transactions in the network.
4. Business nodes listen for new block announcements and merge them into their ledgers.
   * Any party interested and authorized to use a class of data may subscribe to the data, and 
A transaction in a block will have a verification level associated with it and it may pass through multiple phases of verification.   


Phase 1: System owner approval, Enterprise validation of transactions within the block   
Phase 2: Enterprise recognition of approval per block   
Phase 3: Internal audit of approval process per block   
Phase 4: External audit or settlement of transaction   


Each party can choose their set of rules and their own level of risk tolerance, ranging from 0-confirmation transactions to waiting for a certain level of verification.
The combination of all of the above rules and infrastructure provides a decentralized, secure ledger  for achieving distributed consensus and ordering of signed transactions.
