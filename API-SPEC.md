# Order
## Order/GetOrderListAsync
Request:
```json
{
 "Data":{
     "startdate":"2022-08-12",
     "enddate":"2022-08-27"
 }   
}
```

## Order/GetOrderAsync
Request:
```json
{
 "Data":{
     "orderNumber":"C202208260846",
     "orderType":1
 }   
}
```

## Order/CreateOrderAsync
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


## Order/UpdateOrderAsync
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


## Order/DeleteOrderAsync
Request:
```json
{
 "Data":{
     "orderNumber":"C202208260133",
     "orderType":1
 }   
}
```
