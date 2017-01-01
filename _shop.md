## shop/home
### 参数
空

### 返回值
* code  integer，状态码，1表示成功。
* goodsList  数据格式为json对象。
<br>示例格式<br>
{"banner":[{"goodsId":"JLZT201701011253","goodsName":"枕头","imgUrl":"www.***"},{"goodsId":"JLZT201701011253","goodsName":"枕头","imgUrl":"www.***"}],"recommendGoods":[{"goodsId":"JLZT201701011253","goodsName":"枕头","imgUrl":"www.***","price"："100~200"},{"goodsId":"JLZT201701011253","goodsName":"枕头","imgUrl":"www.***","price"："100~200"}]}

说明：banner与recommandedGoods的数量为可变但为空的。


## shop/goodsList
### 参数
* type  integer，商品类型，1表示床单，2表示被罩，3表示枕套，21表示被子，31表示枕头...待定
* page  integer，当前页数，页数从1开始

### 返回值
* code       integer,状态码，1表示成功
* pageNum    integer,每页的商品个数，该值由服务器返回，因为这样可以由服务其随时控制，而不需要小程序发布版本
* goodsList  json对象
<br>示例格式<br>
[{"goodsId":"JLZT201701011253","goodsName":"枕头","imgUrl":"www.***","price"："100~200"},{"goodsId":"JLZT201701011253","goodsName":"枕头","imgUrl":"www.***","price"："100~200"},
{"goodsId":"JLZT201701011253","goodsName":"枕头","imgUrl":"www.***","price"："100~200"}]


## shop/goodsDetail
### 参数
* goodsId  string,商品Id,在首页和商品列表接口返回的结果中含有。

### 返回值
* code            integer,状态码，1表示成功 
* name            string，商品名称
* imgUrls         json对象，商品展示图片链接，有多个，数量不定
<br>示例格式<br>
["www.***","www.***","www.***"]
* specifications  json对象,可选规格
<br>示例格式
{"2*1.8":{"price":100},"2*1.8":{"price":100},"2*1.8":{"price":100}}
* remarks         string,商品说明，一段长文字，具体格式待定


## shop/search
### 参数
* keyWord     string，关键词

### 返回值
* code        integer,状态码,1表示成功
* goodsList   json对象,商品列表
<br>示例格式<br>
[{"goodsId":"JLZT201701011253","goodsName":"枕头","imgUrl":"www.***","price"："100~200"},{"goodsId":"JLZT201701011253","goodsName":"枕头","imgUrl":"www.***","price"："100~200"},
{"goodsId":"JLZT201701011253","goodsName":"枕头","imgUrl":"www.***","price"："100~200"}]