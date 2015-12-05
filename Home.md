Welcome to the DiningHouse wiki!
### 这里的内容也很重要
本地开发时显示的url根路径：http://localhost:8000/DiningServer/      （这个是服务号的根路径， OAM平台的路径会不一样）
服务号路径均是在根目录下

 # index  首页 url
    index/
### 商品评价相关
    # 获取商品的评价界面
    getJudgeMealPage/
    # 获取商品评价
    getMealJudge/
    # 评价商品
    judgeMeal/
### 商品相关
    # 获取商品详情页面
    getMealDetail/
### 订单相关
    # 获取我的订单页面 未付款 配送中 待评价
    getMyBill/
    # 下单
    # 去下单页面
    gotoOrderPage/
    # 创建订单接口      返回创建订单成功并提示去支付  的界面
    createOrder/
    # 支付订单接口
    payOrder/
    # 获取我的订单
    getOrder/
    # 确认送达接口
    ensureSend/

### 个人相关
    # 获取我的资料 、更新资料
    getMyDetailInfoPage/
    modifyMyDetailInfo/
    # 我的钱包

    