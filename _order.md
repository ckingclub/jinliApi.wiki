## order/add
### 参数
* openId       string,用户唯一标识
* orderDetail  json对象
<br>格式说明<br>
[{"goodsId":"JLZT201601011243","specifications":"2\*4","number":1,"price":110},{"goodsId":"JLZT201601011243","specifications":"2\*4","number":1,"price":110},{"goodsId":"JLZT201601011243","specifications":"2*4","number":1,"price":110}]

### 返回值
* code         integer,状态码，1表示成功
* orderId      string,订单号

## order/cancleOrder
## 参数
* orderId   string,订单唯一标识

## 返回值
code    integer,状态码，1表示成功


## order/orderList
### 参数
* openId   string,用户唯一标识

### 返回值
* code         integer,状态码,1表示成功
* orderList    json对象，订单列表
<br>格式说明<br>
[{"orderId":"JLOR201701011243","price":"234","goodsList":{"枕头"："www.\*,"枕头"："www.\*,"枕头"："www.\*"},"created_at":"20170101142315"},{"orderId":"JLOR201701011243","price":"234"，"goodsList":{"枕头"："www.\*,"枕头"："www.\*,"枕头"："www.\*"},"created_at":"20170101142315"},{"orderId":"JLOR201701011243","price":"234"，"goodsList":{"JLZT201701011234"：["枕头","www.\*"],"JLZT201701011234"：["枕头","www.\*"],"JLZT201701011234"：["枕头","www.\*"]},"created_at":"20170101142315"}]


## order/orderDetail
### 参数
* orderId      string,订单ID,订单唯一标识

### 返回值
* code          integer,状态码，1表示成功
* status        string,订单状态
* orderDetail   json对象
<br>格式说明<br>
{{"goodsId":"JLZT201701011243","name":"枕头","specifications":"2*2","num":1,"price",100,"imgUrl":"www.***"},
{"goodsId":"JLZT201701011243","name":"枕头","specifications":"2*2","num":1,"price",100,"imgUrl":"www.***"},
{"goodsId":"JLZT201701011243","name":"枕头","specifications":"2*2","num":1,"price",100,"imgUrl":"www.***"},"price":300}


## order/addShoppingCart
### 参数
* openId      string,用户唯一标识
* goodsId     string,商品唯一标识
* specifications  string,规格
* num          integer,数量

### 返回值
* code        integer,状态码,1表示成功


## order/shoppingCar
### 参数
* openId      string,用户唯一标识

### 返回值
* code              integer,状态码，1表示成功
* shoppingCartList   json对象
<br>格式说明<br>
{"goodsId":"JLZT201701011243","name":"枕头","specifications":"2*2","imgUrl":"www.***","num":1,"price":100}

## order/editShoppingCart
### 参数
* openId       string,用户唯一标识
* goodsId      string，商品唯一标识
* option       integer，具体操作，如+1，-1等

### 返回值
* code         integer,状态码，1表示成功