ANE对所有渠道封装成了通用的事件和方法。主要包括`初始化`,`登录`,`注销`,`支付`

## 事件
事件通过StatusEvent回传，其中`event.code`为响应事件，包括:

	HeTuGameSDK.SDK_HETU_INIT  初始化事件
	HeTuGameSDK.SDK_HETU_LOGIN  登录事件，会返回登录的结果。如`uid`,`token`
	HeTuGameSDK.SDK_HETU_LOGOUT  注销事件
	HeTuGameSDK.SDK_HETU_PAY     支付事件

`event.level`为返回的json数据，当所做操作成功时， 数据带data属性， 否则返回error。data/error不会同时存在。如:

	{"data":"success"}    成功，数据仅为一个success的字符串
	{"error":{"code":11,"message":"pay cancel"}}    失败，返回详细的失败信息
	{"data":{"uid":"xxx","token":"xxx"}}    登录成功后返回，用户ID和Token


## 方法
创建SDK对象，指定渠道并设置事件监听

	var sdk:HeTuGameSDK = new HeTuGameSDK('com.l1fan.ane.渠道ID');
	sdk.addEventListener(StatusEvent.STATUS,statusHandler);

### 初始化
某些渠道需要一定的配置，请先完成配置部分，再进行下一步操作。具体请查看[如何配置渠道](./配置渠道)

	var init:Object = new Object();
	init.appId = "xxx";
	init.appKey = "xxx";
	sdk.init(JSON.stringify(init));
	//sdk.init()    如果不需要代码中传参，直接调用初始化方法

初始化完成后会触发事件，并返回相关json数据，根据`data/error`判断成功失败。之后再进行下一步操作

|参数		|说明								|备注|
|-----------|-----------------------------------|-------|
|appId		|在渠道平台申请的应用ID				| 泛指渠道分配的用于标识客户端的ID, 如`appid`,`gameid`,`xxxid`
|appKey		|在渠道平台申请的客户端Key			| 泛指各类用于客户端使用的Key，如`appkey`,`gamekey`,`apikey`,`xxxkey`
|appSecret|渠道分配的app secret				| 泛指客户端安全相关的参数，如`security key`等
|cpId     |渠道分配的CP、厂商、内容方ID  |

以上参数均为可选参数，部分渠道会将参数放到配置文件中进行读取，注意查看配置文件。某些渠道的特殊参数等请查看[文档](./配置渠道)

> 如果要使用本项目的Demo进行测试请参考[Demo相关参数](./Demo参数)

### 用户登录
不需要传递参数

	sdk.userLogin();

完成后触发登录事件，登录成功返回的json数据中均包含`token`信息。用于服务端进一步获取用户信息或验证登录

### 用户退出
不需要传递参数

	sdk.userLogout();

完成后触发注销事件，返回相关数据

### 支付

	var pay:Object = new Object();
	pay.amount = 100;       //支付金额，以分为单位
	pay.pname = "100元宝";  //支付商品名
	pay.pid = "4001";       //支付商品ID
	pay.orderId = "xxx";    //订单号
	pay.ext = "xxx";        //扩展参数，会原样返回给服务端
	sdk.pay(JSON.stringify(pay));

完成后触发支付事件，返回支付结果信息

支付详细参数

|必需参数		|说明								|备注|
|----------	|--------------------------------	|-------|
|amount		|支付金额，以分为单位					|
|pname		|商品名称								|
|pid		|商品id								   |  有些渠道要求后台分配商品编码，将其放在此处传递
|orderId	|订单号								|
|ext		|扩展信息，会原样返回服务端				|  i苹果渠道，请将订单号放到ext中透传

其他参数除了备注明确需要的均可不填

|其他参数		|说明								|备注|
|-----------|-----------------------------------|-------|
|qihooUid	|奇虎360用户id						|qihoo360渠道必需
|notifyUrl	|支付结果通知地址						|qihoo360,oppo,youku 渠道必需
|uid 		|游戏用户id 							|qihoo360渠道必需
|uname 		|游戏用户名 							|qihoo360渠道必需
|payID		|支付ID 								|快用渠道必需

### 其他方法
使用通用的方法调用方式

	sdk.call(action,data);

	//比如:
	sdk.call("switchAccount");
	sdk.call("toolBarShow");

其中`action`为要执行的操作，`data`为参数(可选)。
