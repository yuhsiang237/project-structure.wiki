# Order

The default server url : https://localhost:44379/  
example:https://localhost:44379/order/UpdateOrderAsync

## Order/GetOrderListAsync
Method:POST  
Request:
```json
{
 "Data":{
     "startdate":"2022-08-12",
     "enddate":"2022-08-27"
 }   
}
```

Response:
```json
{
    "data": [
        {
            "orderNumber": "C202208260131",
            "orderType": 1,
            "remark": null,
            "createdDate": "2022-08-26T16:25:40.073"
        },
        {
            "orderNumber": "C202208260132",
            "orderType": 1,
            "remark": null,
            "createdDate": "2022-08-26T16:28:31.747"
        },
        {
            "orderNumber": "C202208260137",
            "orderType": 1,
            "remark": "test",
            "createdDate": "2022-08-26T16:41:07.91"
        },
        {
            "orderNumber": "C202208260332",
            "orderType": 1,
            "remark": "test",
            "createdDate": "2022-08-26T16:57:00.817"
        },
        {
            "orderNumber": "C202208260498",
            "orderType": 1,
            "remark": "Test",
            "createdDate": "2022-08-26T15:58:20.443"
        },
        {
            "orderNumber": "C202208260499",
            "orderType": 1,
            "remark": "Test",
            "createdDate": "2022-08-26T15:57:27.49"
        },
        {
            "orderNumber": "C202208260815",
            "orderType": 1,
            "remark": "test",
            "createdDate": "2022-08-26T16:56:57.313"
        },
        {
            "orderNumber": "C202208260821",
            "orderType": 1,
            "remark": "test",
            "createdDate": "2022-08-26T17:04:03.497"
        }
    ]
}
```

## Order/GetOrderAsync
Method:POST  
Request:
```json
{
 "Data":{
     "orderNumber":"C202208260846",
     "orderType":1
 }   
}
```
Response:
```json
{
    "data": {
        "orderNumber": "C202208260846",
        "orderType": 1,
        "remark": "test",
        "createdDate": "2022-01-01T00:00:00"
    }
}
```

## Order/CreateOrderAsync
Method:POST  
Request:
```json
{
 "Data":{
     "orderType":1,
     "CreatedDate":"2022-01-01",
     "remark":"test"
 }   
}
```
Response:
```json
{
    "data": {
        "orderNumber": "C202208290152",
        "orderType": 1
    }
}
```

## Order/UpdateOrderAsync
Method:POST  
Request:
```json
{
 "Data":{
     "orderNumber":"C202208260133",
     "orderType":1,
     "remark":"test update"
 }   
}
```
Response:
```json
{
    "data": true
}
```

## Order/DeleteOrderAsync
Method:POST  
Request:
```json
{
 "Data":{
     "orderNumber":"C202208260133",
     "orderType":1
 }   
}
```
Response:
```json
{
    "data": true
}
```