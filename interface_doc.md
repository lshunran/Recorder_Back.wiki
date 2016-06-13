#接口文档

###baseURL:http://lshunran.com:3000

###登录
	请求路径:baseURL/recorder/login
	客户端发送(POST)：{
		“phoneNumber”:String,//先定义为String
		"password":String
		}
		
	
	服务器返回：
		成功：
		{
		“username”：String,
		"token":String,
		"score":Int,
		"friendList":[{
					"phone":String,
					"username":String,
					"score":Int
			},
			...
			],
		“HabitList”:[{
					"habitId":String
					"catalog":Int,//0代表时间点习惯,1代表时间长度习惯，2代表做没做习惯，3次数习惯
					"date":["YYYY/MM/DD","YYYY/MM/DD",...],(STRING数组)
					"feature":String(看catalog是什么这个字段就对应是什么，例如catalo=1，feature就为时间长度习惯下的durationMinutes)
					"name":String,
					"score":int
					},...]
		
		}
		
		失败：{
			"wrong password."或其他string提示语
		}

###注册
	请求路径:baseURL/recorder/reg
	客户端发送(POST)：
	{
		“phoneNumber”：String,
		"username":String,//昵称
		"password":String
	}
	服务器返回:

	成功：
	{
  		"errCode": String
	}

	失败：
	{
 		 "errCode": String
	}
	
###好友排名
	请求路径:baseURL/recorder/rank
	客户端发送(POST)：
		{
			“phoneNumber”：String
		}
	服务器返回：
	成功：
	{
		errCode:Int
		FriendList(注意！！这个列表是按升序排的):[{
					"phoneNumber":String,
					"username":String,
					"score":Float//加权后的分数
		},...]
	}
	失败：{
		errCode:Int
	}

###好友列表
	请求路径:baseURL/recorder/list
	客户端发送(POST)：
		{
			“phoneNumber”：String
		}
	服务器返回：
		成功：
		{
			errCode:Int
			FriendList:[{
						"phoneNumber":string,
						"username":String,
						"score":Float						...
			}]
		}
		失败：{
			errCode:Int
		}		

###查找用户
	请求路径:baseURL/recorder/search
	客户端发送(POST)：
		{
			“phoneNumber”：String
		}
	服务器返回：
		成功：
		{
			errCode：0
			“isExist”: int//1表示存在，0表示不存在
		}
		失败：
		{
			“errCode”:Int
		}

###添加好友
	请求路径:baseURL/recorder/add
	客户端发送（POST）：
		{
			“phoneNumber”：String									//自己的电话号码
			"addPhoneNumber"：String  									//要添加的好友的电话号码
		}
	服务器返回：
		成功：
		{
			"errCode": 0
			"phoneNumber":String
			"score":int
			"username":String
		}
		失败：
		{
			//好友已经存在
			”errCode“: 1
		}

###添加习惯
	请求路径:baseURL/recorder/addhabit
	客户端发送（POST）：
		{
			“phoneNumber”：String							"catalog":int
			"feature":string
			"name":string
		}
	服务器返回：
		成功：
		{
			"errCode": 0
			"id":string
		}
		失败：
		{
			”errCode“: 1
		}
	
###添加习惯
	请求路径:baseURL/recorder/updatehabit
	客户端发送（POST）：
		{
			“phoneNumber”：String							"id":String
			"score":int //更新原来的分数
			"date":string //插入新日期
		}
	服务器返回：
		成功：
		{
			"errCode": 0
		}
		失败：
		{
			”errCode“: 1
		}
		
###获取习惯
	请求路径:baseURL/recorder/gethabit
	客户端发送（POST）：
		{
			“phoneNumber”：String				
		}
	服务器返回：
		成功：
		{
			"errCode": 0
			"habitList":[{
					"habitId":String
					"catalog":Int,//0代表时间点习惯,1代表时间长度习惯，2代表做没做习惯，3次数习惯
					"date":["YYYY/MM/DD","YYYY/MM/DD",...],(STRING数组)
					"feature":String(看catalog是什么这个字段就对应是什么，例如catalo=1，feature就为时间长度习惯下的durationMinutes)
					"name":String,
					"score":int,
					"id":String//谁的习惯就是谁的phoneNumber
					},...]
		}
		失败：
		{
			”errCode“: 1
		}