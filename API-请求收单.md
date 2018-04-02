nework.trade.page.pay
公共请求参数

参数	类型	必须	最大长度	描述	示例
app_id	string	是	32	开发者应用ID
201803131959011001
method
string
是	256	接口名称
nework.trade.page.pay
format
string
是
40	仅支持JSON
JSON
charset
string
是
10	编码格式，仅支持UTF-8
UTF-8
sign
string
是
256	请求参数排序按名称签名后使用base64转码的验签串

signtype
string
是
5	签名类型，仅支持RSA2
RSA2
timestamp
string
是
19	发送时间戳，格式yyyy-MM-dd HH:mm:ss
2018-03-13 15:20:22
version
string
是
3	接口版本号
1.0
notify_url
string
否
256	App接受消息的回调地址
http://api.app.com
return_url
string
否	256	同步返回地址
http://nework.net
biz_content	string
是
-	业务请求参数，最大长度不限，除公共参数外所有请求的参数都放在这个参数中传递

业务请求参数

参数	类型	必须	最大长度	描述	示例
trade_no	string
是	64	订单号，64个字符以内、可包含字母、数字、下划线；需保证在应用端不重复
201803131832211000
公共响应参数

参数	类型	必须	最大长度	描述	示例
code	string
是	-	网关错误代码	10001
msg	string
是	-	网关错误描述	签名不正确
sub_code	string
否	-	业务错误代码	ETH.DISCONNECT
sub_msg	string
否	-	业务错误描述	以太节点连接中断
biz_content	string
否	-	业务响应参数	
sign	string
是	-	参数排序后签名	
业务响应参数

参数	类型	必须	最大长度	描述	示例
app_id	string
是	32	开发者应用ID
201803131959011001
method	string	是	256	接口名称	nework.trade.page.pay
trade_no	string	是	64	收单编号	201803131832211000
wallet	string
否	-	钱包地址，40位16进制字符	0x1234567890abcdef1234567890abcdef12345678
timestamp	string
否	19	发送时间戳，格式yyyy-MM-dd HH:mm:ss
2018-03-13 15:20:22
wallet_url
string
是	256	返回钱包地址页面	http://nework.net/wallet?app_id=
201803131959011001&method=nework.trade.page.pay.wallet&biz_content={}....
请求示例

localhost:4000/gateway?biz_content={"trade_no": "112233"}&method=nework.trade.page.pay&app_id=nework
响应示例


localhost:4000/gateway?biz_content={"trade_no": "112233", "wallet_address":"0xAb94990D41e0dcCe907AfBF65162cAEf40A7d74E"}&method=nework.trade.page.pay.wallet&app_id=nework
异常示例


错误代码

错误码	错误描述	解决方案
WALLET.UNKNOWN	未知错误	联系平台
WALLET.NO_AVAILABLE	没有可用的地址	稍后重发请求
