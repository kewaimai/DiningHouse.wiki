    ### 首页
    前面需要加路径 /DiningOAM  除了login是get请求之外 其他均使用post请求。
    除了login和index返回html页面，其他返回json数据，需前端动态生成需要显示的html页面
 
    login/
    index/

    ### 用户部分url

    getUserNumber/
    getUserCount/

    ### 订单部分url

    getOrderCount/
    getOrderList/

    ### 餐品部分url

    getMealList/
    updateMealInfo/
    addMeal/

    ### 分店部分url

    getHouses/
    addHouse/
    updateHouseInfo/

    ### 评价部分的url

    getAllJudge/
    getJudgeDistribute/