## Stage info

**GET /api/v1/stage_info/**

request
_empty_

response
```json
{
  "current_sold": 2921.0, 
  "max_sold": 27200, 
  "stage_end_time": null, 
  "stage_name": "Crowdsale"
}
```
if the value of the stage_end_time key is null, it means that at the moment no stage is executed, and the value of the stage_name key is the name of the last stage that was executed.

## Wallet info

**GET /api/v1/wallet_info/?address=0x0C786d34f04B243e15d735c6A9502445eB88a2Ee**

### request

params:
- address - wallet address

### response

```json
{
  "balance": 99923999999999999900402, 
  "token_balance": 88920000000000000000, 
  "whitelisted": true
}
```

**POST /api/v1/login/**

### request

params:
- username - admin username from file api_admins.csv
- password - admin password from file api_admins.csv

### response

```json
{
  "success": true
}
```

**GET /api/v1/logout/**

### request

empty

### response

```json
{
  "success": true
}
```

**POST /api/v1/add_buyers/**

_Admins only_

### request

params:
csvfile.csv - file in csv format with one column. In all rows must be one address. If one of the row not in end of file is empty, transaction failed.

### response

```json
{
  "success": true
}
```

**POST /api/v1/add_airdropers/**

_Admins only_

### request

params:
csvfile.csv - file in csv format with one column. In all rows must be one address. If one of the row not in end of file is empty, transaction failed.

### response

```json
{
  "success": true
}
```

**POST /api/v1/to_checksum_addr/**

### request

params:
```json
{
  "address": "0x2D0F8cF3903A1B748107B2C04dbC1a824f3A0138"
}
```

### response - success

```json
{
  "address": "0x2D0F8cF3903A1B748107B2C04dbC1a824f3A0138"
}
```

### response - fail

```json
{
  "error": "It is not an address"
}
```