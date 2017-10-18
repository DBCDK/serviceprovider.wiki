# /Order

Consist of two subfunctions:
1. /Order/Availability		Can this item be ordered / made available for the currently logged in user
1. /Order/Order	Order a copy OR remove an existing order.


## Availability

{{service-host}}availability?access_token={{access_token}}&pretty={{pretty}}&timings={{timings}}&pid={{pid}}

```json
"holdingStatus": {
	"willLend": false
},
```
No copy available or user can not lend copy

```json
"holdingstatus": {
      "willLend": true,
      "expectedDelivery": "2016-04-15"
    },
```
Copy not available, but user can lend after expectedDelivery

```json
        "orderPossible": true
```
User can order title

Full example
```json
{
    "statusCode": 200,
    "data": {
        "holdingStatus": {
            "willLend": false
        },
        "orderPossible": true
    },
    "timings": {
        "total": 306,
        "external": 301
    }
}
```

## Order

### Create new order

To create a new order a pid is required along with delivery branch and locally required information listed in the "orderParameters" in /libraries

```json
            "orderParameters": [
                "cpr",
                "pincode",
                "email"
            ]
```
Usually User ID, pin and email.


### Delete existing order
