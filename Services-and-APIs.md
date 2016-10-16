![](https://cloud.githubusercontent.com/assets/7492322/19414279/5128b8ec-92fc-11e6-8f33-8dcf44657b7b.png)     

###Web APIs

####Transactions
#####GET http(s)://{WEB_NODE_HOST}:{PORT}/transaction/{tx_id}?rows=int&offset=int
|Parameter  |Param Type | Data Type  | Required   |
|:---------|:---------|:----------|:----------|
|tx_id      |path param |UUID        |no          |
|rows       |query param|integer     |no          |
|offset     |query param|integer     |no          |
|block_id   |query param|integer     |no          |
|actor      |query param|string      |no          |
|entity     |query param|string      |no          |
|transaction_type     |query param   |string      |no     |

```python
//Example Response
[
    {
        "header": {
            "create_ts": 1432238220,
            "business_unit": "",
            "family_of_business": "",
            "line_of_business": "",
            "owner": "",
            "transaction_type": "Profile Update"
        },
        "payload": {
            # fill in with official + valid looking json
        }
    },
    ...
]

```  

### POST http(s)://{WEB_NODE_HOST}:{PORT}/transaction

Insert new transaction

#### Header Parameters
|Paremeter         |Param Type    |Data Type              |Required     |
|:-----------------|:-------------|:----------------------|:------------|
|create_ts         |json          |integer/Unix epoch time|yes          |
|buisiness_unit    |json          |string                 |no           |
|family_of_business|json          |string                 |no           |
|line_of_business  |json          |string                 |no           |
|owner             |json          |string                 |yes          |
|transaction_type  |json          |string                 |yes          |
|actor             |json          |string/UUID            |no           |
|entity            |json          |string/UUID            |no           |

```python
//Example Request Body
{
  "header": {
    "create_ts": 1432238220,
    "business_unit": "",
    "family_of_business": "",
    "line_of_business": "",
    "owner": "Marketplace",
    "transaction_type": "",
    "actor": "SWID",
    "entity": "FORM_ID"
  },
  "payload": {
    "swid": "",
    "action":"created",
    "form_id":""
  }
}
```   

###Block Verification's   

##### GET http(s)://{WEB_NODE_HOST}:{PORT}/transaction/{tx_id}?rows=int&offset=int

List of block verification signatures

|Parameter       |Param Type      |Data Type      |Required       |
|:---------------|:---------------|:--------------|:--------------|
|blockid         |path param      |integer        |no             |
|rows            |query param     |integer        |no             |
|offset          |query param     |integer        |no             |

```python
[
{
        "verification_id":      guid,
        "verified_ts":          timestamp,
        "block_id":             int,
        "signature":            json,
        "owner":                varchar,
        "phase":                int,
        "transaction_info":     json,
        "previous_block_hash":  json
},
...
]
```