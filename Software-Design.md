### Component Overview

![](https://cloud.githubusercontent.com/assets/7492322/19414282/71a6a64c-92fc-11e6-9707-ac5488c52908.png)     

This is a general rough draft of functionality and APIs that each manager will need to provide.   

###Service APIs
```
MessageManager
    - broadcast_message(message) // send message to all connected nodes
    - send_message(message, recipient_node) // point to point messaging
    - consume_message(message) // handles the message to trigger appropriate internal logic
TransactionManager
    - get_new_transactions() // get transactions without block assignments
    - get_transactions(block, phase)
    - create_transaction(transaction)
    - update_transaction(transaction)
    - sign_transaction(transaction) //add to transaction signature block
VerificationManager
    - get_verfications(block, phase)
    - create_verification(verification)
    - sign_transactions(transactions) //generates a verification based on a set of transactions
    - sign_verifications(verifications) // generates a verification based on a set of verifications
    - get_prior_block_hash(block, phase) //determines a prior block hash
SubscriptionManager
    - get_subscriptions
    - get_subscription
    - create_subscription
    - update_subscription
    - delete_subscription
PhaseManager
    - execute_phase(block_id, phase_idx)
    - trigger_phase_listeners(block_id, phase_idx) //trigger custom phase processing logic service owners wish to perform.
    - schedule_phase(block_id, phase_idx)
ClusterManager
    - get_neighbor_nodes(node) //query a connected node for it's list of neighbors
    - find_all_provisioned_nodes() //comb the blockchain for a history of provisioned nodes
    - register_node(node)
    - handle_node_connection_request(node)
    - disconnect_node(node)
    - prioritize_nodes(nodes) // prioritizes each neighbor vs candidates, submits connection requests and disconnects
    - search_for_nodes() // updates the collection of candidate nodes
    - request_registration(node) // request the other node to register with this one
```