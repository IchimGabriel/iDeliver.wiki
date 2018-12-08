## Data Base Design and Documentation

![](https://github.com/IchimGabriel/iDeliver/blob/master/iDeliverDemo/iDeliver/Content/Images/db_schema.png)
* In table above is missing Address field, which is a string
*
`Driver
----
* **DriverId** PK int
* **DriverIdentity** string
* **Name** string
* **OnLine** bool
* **OnDelivery** bool 

Order
----
* **OrderId** PK int
* **TimeStamp** datetime
* **Address** string
* **Total** decimal
* **Commossion** decimal
* **IsDelivered** bool
* **DriverIdentity** string
* **ShopIdentity** string
* **DriverId** int FK >- Driver.DriverId
* **ShopId** int FK >- Shop.ShopId

Shop
----
* **ShopId** PK int
* **ShopIdentity** string 
* **Name** string
* **Open** bool`