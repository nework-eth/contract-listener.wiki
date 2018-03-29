# Nework 交易接口

+ nework.trade.page.pay 请求收单
+ nework.trade.page.pay.wallet 确认钱包地址
+ nework.trade.page.pay.status 收单状态查询
+ nework.trade.page.pay.confirm 收单确认
+ nework.trade.withdraw 提现
+ nework.trade.withdraw.status 提现状态查询
+ nework.account.query 账户查询
+ nework.account.trade.query 交易明细查询

## 公共请求参数

| 参数 | 类型 | 必须 | 最大长度 | 描述 | 示例 |
| - | :-: | :-: | :-: | :- | :- |
| app_id | string | 是 | 32 | 开发者应用ID | 201803131959011001 |
| method | string | 是 | 256 | 接口名称 | nework.trade.page.pay |
| format | string | 是 | 40 | 仅支持JSON | JSON |
| charset | string | 是 | 10 | 编码格式，utf-8, gbk, gb2312 | utf-8 |
| sign | string | 是 | 256 | 请求参数的签名串 | |
| signtype | string | 是 | 5 | 签名类型，仅支持rsa2 | rsa2 |
| timestamp | string | 是 | 19 | 发送时间戳，格式yyyy-MM-dd HH:mm:ss | 2018-03-13 15:20:22 |
| version | string | 是 | 3 | 接口版本号 | 1.0 |
| notify_url | string | 否 | 256 | App接受消息的回调地址 | http://api.app.com |
| return_url | string | 否 | 256 | 同步返回地址 | http://nework.com/Xk8sd29 |
| biz_content | string | 是 | - | 业务请求参数，最大长度不限，除公共参数外所有请求的参数都放在这个参数中传递 |
| | | | | |

## 公共响应参数

| 参数 | 类型 | 必须 | 最大长度 | 描述 | 示例 |
| - | :-: | :-: | :-: | :- | :- |
| code | string | 是 | - | 网关返回码，详见说明 | 10001 |
| msg | string | 是 | - | 网关返回码描述，详见说明 | pay failed |
| sub_code | string | 否 | - | 业务返回码 | ETHEREUM NET DISCONNECT |
| sub_msg | string | 否 | - | 以太坊网络断开 |
| sign | string | 是 | - | 签名 | xxxxxxxx= |
| | | | | |

## nework.trade.page.pay 请求收单

### 请求参数

| 参数 | 类型 | 必须 | 最大长度 | 描述 | 示例 |
| - | :-: | :-: | :-: | :- | :- |
| trade_no | string | 是 | 64 | 订单号，64个字符以内、可包含字母、数字、下划线；需保证在应用端不重复 | 201803131832211000 |
| | | | | |

### 响应参数
| 参数 | 类型 | 必须 | 最大长度 | 描述 | 示例 |
| - | :-: | :-: | :-: | :- | :- |
| trade_no | string | 是 | 64 | 订单号，64个字符以内、可包含字母、数字、下划线；需保证在应用端不重复 | 201803131832211000 |
| wallet | string | 否 | - | 钱包地址 | 0x1234567890abcdef1234567890abcdef12345678 |
| wallet_url | string | 是 | 256 | 返回钱包地址页面 | http://wallet.pay.com |
| | | | | |

## nework.trade.page.pay.wallet 确认钱包地址

### 请求参数

| 参数 | 类型 | 必须 | 最大长度 | 描述 | 示例 |
| - | :-: | :-: | :-: | :- | :- |
| trade_no | string | 是 | 64 | 订单号，64个字符以内、可包含字母、数字、下划线；需保证在应用端不重复 | 201803131832211000 |
| wallet_address | string | 是 | - | 钱包地址 | 0x1234567890abcdef1234567890abcdef12345678 |
| | | | | |

### 响应参数

| 参数 | 类型 | 必须 | 最大长度 | 描述 | 示例 |
| - | :-: | :-: | :-: | :- | :- |
| trade_no | string | 是 | 64 | 订单号，64个字符以内、可包含字母、数字、下划线；需保证在应用端不重复 | 201803131832211000 |
| wallet_address | string | 是 | - | 钱包地址 | 0x1234567890abcdef1234567890abcdef12345678 |
| | | | | |

## nework.trade.page.pay.status 收单状态查询

### 请求参数

| 参数 | 类型 | 必须 | 最大长度 | 描述 | 示例 |
| - | :-: | :-: | :-: | :- | :- |
| trade_no | string | 是 | 64 | 订单号，64个字符以内、可包含字母、数字、下划线；需保证在应用端不重复 | 201803131832211000 |
| | | | | |

### 响应参数 

| 参数 | 类型 | 必须 | 最大长度 | 描述 | 示例 |
| - | :-: | :-: | :-: | :- | :- |
| trade_no | string | 是 | 64 | 订单号，64个字符以内、可包含字母、数字、下划线；需保证在应用端不重复 | 201803131832211000 |
| trade_amount | float | 是 | - | 提现金额 | 88.88 |
| trade_status | string | 否 | 交易状态 | 进行中 |
| trade_time | string | 是 | 19 | 转账时间戳，格式yyyy-MM-dd HH:mm:ss | 2018-03-13 15:20:22 |
| arival_time | string | 是 | 19 | 到账时间戳，格式yyyy-MM-dd HH:mm:ss | 2018-03-13 15:20:22 |
| from | string | 否 | - | 钱包地址 | 0x1234567890abcdef1234567890abcdef12345678 |
| to | string | 否 | - | 钱包地址 | 0xabcdef1234567890abcdef1234567890abcdef12 |
| txhash | string | 否 | - | 链上交易记录 | 0x1234567890abcdef1234567890abcdef1234567890abcdef1234567890abcdef |
| gas | string | 否 | float | 交易费用 | 0.00001 |
| | | | | |

## nework.trade.withdraw 提现

### 请求参数

| 参数 | 类型 | 必须 | 最大长度 | 描述 | 示例 |
| trade_no | string | 是 | 64 | 订单号，64个字符以内、可包含字母、数字、下划线；需保证在应用端不重复 | 201803131832211000 |
| wallet | string | 是 | - | 钱包地址 | 0x1234567890abcdef1234567890abcdef12345678 |
| trade_amount | float | 是 | - | 提现金额 | 88.88 |
| | | | | |

### 响应参数

| 参数 | 类型 | 必须 | 最大长度 | 描述 | 示例 |
| - | :-: | :-: | :-: | :- | :- |
| trade_no | string | 是 | 64 | 订单号，64个字符以内、可包含字母、数字、下划线；需保证在应用端不重复 | 201803131832211000 |
| trade_amount | float | 是 | - | 提现金额 | 88.88 |
| trade_status | string | 否 | 交易状态 | 进行中 |
| trade_time | string | 是 | 19 | 转账时间戳，格式yyyy-MM-dd HH:mm:ss | 2018-03-13 15:20:22 |
| arival_time | string | 是 | 19 | 到账时间戳，格式yyyy-MM-dd HH:mm:ss | 2018-03-13 15:20:22 |
| from | string | 否 | - | 钱包地址 | 0x1234567890abcdef1234567890abcdef12345678 |
| to | string | 否 | - | 钱包地址 | 0xabcdef1234567890abcdef1234567890abcdef12 |
| txhash | string | 否 | - | 链上交易记录 | 0x1234567890abcdef1234567890abcdef1234567890abcdef1234567890abcdef |
| gas | string | 否 | float | 交易费用 | 0.00001 |
| | | | | |

## nework.trade.withdraw.status 提现状态查询

### 请求参数

| 参数 | 类型 | 必须 | 最大长度 | 描述 | 示例 |
| - | :-: | :-: | :-: | :- | :- |
| trade_no | string | 是 | 64 | 订单号，64个字符以内、可包含字母、数字、下划线；需保证在应用端不重复 | 201803131832211000 |
| wallet | string | 是 | - | 钱包地址 | 0x1234567890abcdef1234567890abcdef12345678 |
| trade_amount | float | 是 | - | 提现金额 | 88.88 |
| | | | | |

### 响应参数

| 参数 | 类型 | 必须 | 最大长度 | 描述 | 示例 |
| - | :-: | :-: | :-: | :- | :- |
| trade_no | string | 是 | 64 | 订单号，64个字符以内、可包含字母、数字、下划线；需保证在应用端不重复 | 201803131832211000 |
| trade_amount | float | 是 | - | 提现金额 | 88.88 |
| trade_status | string | 否 | 交易状态 | 进行中 |
| trade_time | string | 是 | 19 | 转账时间戳，格式yyyy-MM-dd HH:mm:ss | 2018-03-13 15:20:22 |
| arival_time | string | 是 | 19 | 到账时间戳，格式yyyy-MM-dd HH:mm:ss | 2018-03-13 15:20:22 |
| from | string | 否 | - | 钱包地址 | 0x1234567890abcdef1234567890abcdef12345678 |
| to | string | 否 | - | 钱包地址 | 0xabcdef1234567890abcdef1234567890abcdef12 |
| txhash | string | 否 | - | 链上交易记录 | 0x1234567890abcdef1234567890abcdef1234567890abcdef1234567890abcdef |
| gas | string | 否 | float | 交易费用 | 0.00001 |
| | | | | |

## nework.account.query 账户查询

### 请求参数

无

### 响应参数

返回结果为对象数组，对象字段为：
| 参数 | 类型 | 必须 | 最大长度 | 描述 | 示例 |
| - | :-: | :-: | :-: | :- | :- |
| account_id | int64 | 是 | 32 | 账户编号 | 1 |
| account_name | string | 是 | 32 | 账户名称 | - |
| total_account | float | 是 | - | 可用余额 | 88.88 |
| lock_amount | float | 是 | - | 冻结余额 | 66.666 |
| description | string | 否 | - | 账户描述 | - |
| | | | | |

## nework.account.trade.query 交易明细查询

### 请求参数

| 参数 | 类型 | 必须 | 最大长度 | 描述 | 示例 |
| - | :-: | :-: | :-: | :- | :- |
| start_time | string | 是 | 19 | 起始时间戳，格式yyyy-MM-dd HH:mm:ss | 2018-03-13 15:20:22 |
| end_time | string | 否 | 19 | 结束时间戳，格式yyyy-MM-dd HH:mm:ss | 2018-03-13 15:20:22 |
| page_size | int  | 否 | - | 每页记录数，为空默认20 | 50 |
| pase | int | 否 | - | 请求页数， 为空默认为第1页 | 2 |
| trade_no | string | 否 | 64 | 订单号，64个字符以内、可包含字母、数字、下划线；需保证在应用端不重复，为空默认所有订单 | 201803131832211000 |
| trade_status | string | 否 | - | 订单状态，全部、完成，失败，进行中， 为空默认全部| 完成 |
| trade_type | string | 否 | - | 订单类型，全部、转入，转出，为空默认全部 | 转出 |
| min_amount | float | 否 | - | 金额区间下限，为空默认0 | 0.1 |
| max_amount | float | 否 | - | 金额区间上限，为空默认不限制 | 0.5 |
| | | | | |

### 响应参数

返回结果为对象数组，对象字段为：
| 参数 | 类型 | 必须 | 最大长度 | 描述 | 示例 |
| - | :-: | :-: | :-: | :- | :- |
| trade_no | string | 是 | 64 | 订单号，64个字符以内、可包含字母、数字、下划线；需保证在应用端不重复 | 201803131832211000 |
| trade_amount | float | 是 | - | 提现金额 | 88.88 |
| trade_status | string | 否 | 交易状态 | 进行中 |
| trade_time | string | 是 | 19 | 转账时间戳，格式yyyy-MM-dd HH:mm:ss | 2018-03-13 15:20:22 |
| arival_time | string | 是 | 19 | 到账时间戳，格式yyyy-MM-dd HH:mm:ss | 2018-03-13 15:20:22 |
| from | string | 否 | - | 钱包地址 | 0x1234567890abcdef1234567890abcdef12345678 |
| to | string | 否 | - | 钱包地址 | 0xabcdef1234567890abcdef1234567890abcdef12 |
| txhash | string | 否 | - | 链上交易记录 | 0x1234567890abcdef1234567890abcdef1234567890abcdef1234567890abcdef |
| gas | string | 否 | float | 交易费用 | 0.00001 |
| | | | | |

# Nework 后台接口

+ nework.backstage.user.login 登录
+ nework.backstage.user.changepwd 修改密码
+ nework.backstage.message.query 通知查询
+ nework.backstage.wallet.query 钱包状态查询
+ nework.backstage.wallet.trade.query 钱包交易明细
+ nework.backstage.account.query  账户状态查询
+ nework.backstage.account.amount.manual 修改用户余额，账户状态
+ nework.backstage.account.trade.query 交易记录查询

## nework.backstage.user.login 登录
## nework.backstage.user.changepwd 修改密码
## nework.backstage.message.query 通知查询
## nework.backstage.wallet.query 钱包状态查询
## nework.backstage.wallet.trade.query 钱包交易明细
## nework.backstage.account.query  账户状态查询
## nework.backstage.account.amount.manual 修改用户余额，账户状态
## nework.backstage.account.trade.query 交易记录查询
