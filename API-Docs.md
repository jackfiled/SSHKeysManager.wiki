# SSHKeysManager

# Default

## GET 服务器获得公钥列表

GET /serverLogin

服务器使用脚本和先前获得的token获得一个符合要求的公钥列表，使用这个列表判断当前登录用户是否具有权限
### 权限要求
无
### 传入参数

### 接口返回值
- 200 Authorized_Keys格式字符串
- 404 请求服务器不存在

### 请求参数

|名称|位置|类型|必选|说明|
|---|---|---|---|---|
|token|query|string| 是 |none|

> 返回示例

> 200 Response

```json
[
  "string"
]
```

### 返回结果

|状态码|状态码含义|说明|数据模型|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|成功|Inline|

### 返回数据结构

# 用户管理

## GET 获得用户列表

GET /user

## 接口功能
获得数据库中当前所有已经注册用户的信息

### 权限要求
管理员权限

### 接口返回

- 200 用户列表

> 返回示例

> 200 Response

```json
[
  {
    "id": 0,
    "name": "string",
    "emailAddress": "string",
    "password": "string",
    "permission": 0
  }
]
```

### 返回结果

|状态码|状态码含义|说明|数据模型|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|成功|Inline|

### 返回数据结构

状态码 **200**

|名称|类型|必选|约束|中文名|说明|
|---|---|---|---|---|---|
|*anonymous*|[[User](#schemauser)]|false|none||none|
|» 用户|[User](#schemauser)|false|none|用户|none|
|»» id|integer|true|none||none|
|»» name|string|true|none||none|
|»» emailAddress|string|true|none||none|
|»» password|string|true|none||none|
|»» permission|integer|true|none||none|

## POST 新增一名用户

POST /user

## 接口功能
在数据库中添加一名用户

### 权限要求
管理员权限

### 对结构体中密码的要求
在前端对密码进行SHA256加密之后再传入

### 接口返回值

- 201  用户创建成功

> Body 请求参数

```json
{
  "id": 0,
  "name": "string",
  "emailAddress": "string",
  "password": "string",
  "permission": 0
}
```

### 请求参数

|名称|位置|类型|必选|说明|
|---|---|---|---|---|
|body|body|object| 否 |none|
|» id|body|integer| 否 |none|
|» name|body|string| 是 |none|
|» emailAddress|body|string| 是 |none|
|» password|body|string| 是 |none|
|» permission|body|integer| 是 |none|

> 返回示例

> 201 Response

```json
{
  "id": 0,
  "name": "string",
  "emailAddress": "string",
  "password": "string",
  "permission": 0
}
```

### 返回结果

|状态码|状态码含义|说明|数据模型|
|---|---|---|---|
|201|[Created](https://tools.ietf.org/html/rfc7231#section-6.3.2)|成功|[User](#schemauser)|

## PUT 修改用户信息

PUT /user/{id}

## 接口功能

修改已经存在的用户信息

### 权限要求

管理员权限

### 传入参数

请求地址中的用户编号需同请求体中的相同

### 接口返回值

- 204 修改成功
- 400 请求路径和请求体用户id不相同
- 404 请求用户不存在

> Body 请求参数

```json
{
  "id": 0,
  "name": "string",
  "emailAddress": "string",
  "password": "string",
  "permission": 0
}
```

### 请求参数

|名称|位置|类型|必选|中文名|说明|
|---|---|---|---|---|---|
|id|path|integer| 是 ||none|
|body|body|[User](#schemauser)| 否 | 用户|none|

> 返回示例

> 204 Response

### 返回结果

|状态码|状态码含义|说明|数据模型|
|---|---|---|---|
|204|[No Content](https://tools.ietf.org/html/rfc7231#section-6.3.5)|删除成功|null|

## GET 获得单名用户的信息

GET /user/{id}

### 权限要求

管理员权限

### 传入参数

用户id

### 接口返回值

- 200 单名用户的信息
- 404 用户不存在

### 请求参数

|名称|位置|类型|必选|中文名|说明|
|---|---|---|---|---|---|
|id|path|integer| 是 ||none|

> 返回示例

> 200 Response

```json
{
  "id": 0,
  "name": "string",
  "emailAddress": "string",
  "password": "string",
  "permission": 0
}
```

### 返回结果

|状态码|状态码含义|说明|数据模型|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|成功|[User](#schemauser)|

## DELETE 删除一名用户

DELETE /user/{id}

## 接口功能

删除一名已经存在的用户

### 传入参数

用户id

### 接口返回值

- 204 删除成功
- 404 用户不存在

### 请求参数

|名称|位置|类型|必选|中文名|说明|
|---|---|---|---|---|---|
|id|path|integer| 是 ||none|

> 返回示例

> 204 Response

### 返回结果

|状态码|状态码含义|说明|数据模型|
|---|---|---|---|
|204|[No Content](https://tools.ietf.org/html/rfc7231#section-6.3.5)|删除成功|Inline|

### 返回数据结构

# 用户登录

## POST 用户登录

POST /account/login

执行用户登录操作并且获得认证token

### 权限要求

无权限要求

### 传入参数

用户电子邮件地址和用户密码

用户密码要求SHA256加密

### 接口返回值

- 200 登录成功
- 400 无效的电子邮件地址或者密码

> Body 请求参数

```json
{
  "emailAddress": "string",
  "password": "string"
}
```

### 请求参数

|名称|位置|类型|必选|中文名|说明|
|---|---|---|---|---|---|
|body|body|object| 否 ||none|
|» emailAddress|body|string| 是 ||none|
|» password|body|string| 是 ||none|

> 返回示例

> 200 Response

```json
{
  "name": "string",
  "emailAddress": "string",
  "permission": 0,
  "token": "string"
}
```

### 返回结果

|状态码|状态码含义|说明|数据模型|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|成功|Inline|

### 返回数据结构

状态码 **200**

|名称|类型|必选|约束|中文名|说明|
|---|---|---|---|---|---|
|» name|string|true|none||none|
|» emailAddress|string|true|none||none|
|» permission|integer|true|none||none|
|» token|string|true|none||none|

## POST 注册用户

POST /account/register

创建一名新的用户，具有普通用户的权限

### 权限要求

无权限要求

### 传入参数

电子邮件地址必须是唯一的
密码需要通过SHA256加密

### 接口返回值

- 200 注册成功
- 400 电子邮件地址已经被注册

> Body 请求参数

```json
{
  "name": "string",
  "emailAddress": "string",
  "password": "string"
}
```

### 请求参数

|名称|位置|类型|必选|中文名|说明|
|---|---|---|---|---|---|
|body|body|object| 否 ||none|
|» name|body|string| 是 ||none|
|» emailAddress|body|string| 是 ||none|
|» password|body|string| 是 ||none|

> 返回示例

> 200 Response

### 返回结果

|状态码|状态码含义|说明|数据模型|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|成功|Inline|

### 返回数据结构

## POST 修改密码

POST /account/password

修改一个已存在用户的密码，需要提供旧密码

### 权限要求

无权限要求

### 传入参数

新旧密码都需要经过SHA256加密

### 接口返回值

- 200 密码修改成功
- 400 电子邮件地址或者密码无效

> Body 请求参数

```json
{
  "emailAddress": "string",
  "oldPassword": "string",
  "newPassword": "string"
}
```

### 请求参数

|名称|位置|类型|必选|中文名|说明|
|---|---|---|---|---|---|
|body|body|object| 否 ||none|
|» emailAddress|body|string| 是 ||none|
|» oldPassword|body|string| 是 ||none|
|» newPassword|body|string| 是 ||none|

> 返回示例

> 200 Response

### 返回结果

|状态码|状态码含义|说明|数据模型|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|成功|Inline|

### 返回数据结构

# 服务器管理

## GET 获得服务器列表

GET /server/

获得当前服务器的列表

### 权限要求

管理员权限

### 传入参数

无

### 接口返回值
- 200 服务器信息列表

> 返回示例

> 200 Response

```json
[
  {
    "id": 0,
    "name": "string",
    "token": "string"
  }
]
```

### 返回结果

|状态码|状态码含义|说明|数据模型|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|成功|Inline|

### 返回数据结构

状态码 **200**

|名称|类型|必选|约束|中文名|说明|
|---|---|---|---|---|---|
|*anonymous*|[[Server](#schemaserver)]|false|none||none|
|» 服务器|[Server](#schemaserver)|false|none|服务器|none|
|»» id|integer|true|none||none|
|»» name|string|true|none||none|
|»» token|string|true|none||none|

## POST 添加服务器

POST /server/

创建一台服务器

### 权限要求

管理员权限

### 传入参数

`name`参数是唯一，不能重复
`token`参数是可选，如果留空则由服务器产生

### 接口返回值
- 201 创建成功
- 400 违法的名称

> Body 请求参数

```json
{
  "id": 0,
  "name": "string",
  "token": "string"
}
```

### 请求参数

|名称|位置|类型|必选|中文名|说明|
|---|---|---|---|---|---|
|body|body|object| 否 ||none|
|» id|body|integer| 否 ||none|
|» name|body|string| 是 ||none|
|» token|body|string| 否 ||none|

> 返回示例

> 201 Response

```json
{
  "id": 0,
  "name": "string",
  "token": "string"
}
```

### 返回结果

|状态码|状态码含义|说明|数据模型|
|---|---|---|---|
|201|[Created](https://tools.ietf.org/html/rfc7231#section-6.3.2)|成功|[Server](#schemaserver)|

## GET 获得单个服务器信息

GET /server/{id}

获得单个服务器信息

### 权限要求

管理员权限

### 传入参数

服务器id

### 接口返回值

- 200 服务器信息
- 404 服务器id不存在

### 请求参数

|名称|位置|类型|必选|中文名|说明|
|---|---|---|---|---|---|
|id|path|integer| 是 ||none|

> 返回示例

> 200 Response

```json
{
  "id": 0,
  "name": "string",
  "token": "string"
}
```

### 返回结果

|状态码|状态码含义|说明|数据模型|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|成功|[Server](#schemaserver)|

## PUT 修改服务器信息

PUT /server/{id}

修改已存在的服务器的信息

### 权限要求
管理员权限
### 传入参数
请求路径中的id需要和请求体中的相同

### 接口返回值
- 204 修改成功
- 400 请求非法
- 404 请求修改信息的服务器不存在

> Body 请求参数

```json
{
  "id": 0,
  "name": "string",
  "token": "string"
}
```

### 请求参数

|名称|位置|类型|必选|中文名|说明|
|---|---|---|---|---|---|
|id|path|integer| 是 ||none|
|body|body|object| 否 ||none|
|» id|body|integer| 是 ||none|
|» name|body|string| 是 ||none|
|» token|body|string| 否 ||none|

> 返回示例

> 204 Response

### 返回结果

|状态码|状态码含义|说明|数据模型|
|---|---|---|---|
|204|[No Content](https://tools.ietf.org/html/rfc7231#section-6.3.5)|删除成功|Inline|

### 返回数据结构

## DELETE 删除服务器

DELETE /server/{id}

删除服务器

### 权限要求

管理员权限
### 传入参数
服务器id
### 接口返回值
- 204 删除成功
- 404 服务器不存在

### 请求参数

|名称|位置|类型|必选|中文名|说明|
|---|---|---|---|---|---|
|id|path|integer| 是 ||none|

> 返回示例

> 204 Response

```json
{}
```

### 返回结果

|状态码|状态码含义|说明|数据模型|
|---|---|---|---|
|204|[No Content](https://tools.ietf.org/html/rfc7231#section-6.3.5)|删除成功|Inline|

### 返回数据结构

# 公钥管理

## GET 获得所有公钥列表

GET /sshkeys/

获得目前所有的公钥列表
### 权限要求
管理员权限
### 传入参数
无
### 接口返回值
- 200 密钥对象列表

> 返回示例

> 200 Response

```json
[
  {
    "id": 0,
    "userId": 0,
    "key": "string"
  }
]
```

### 返回结果

|状态码|状态码含义|说明|数据模型|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|成功|Inline|

### 返回数据结构

状态码 **200**

|名称|类型|必选|约束|中文名|说明|
|---|---|---|---|---|---|
|*anonymous*|[[Key](#schemakey)]|false|none||none|
|» 公钥|[Key](#schemakey)|false|none|公钥|none|
|»» id|integer|true|none||none|
|»» userId|integer|true|none||none|
|»» key|string|true|none||none|

## GET 获得某个用户的所有公钥

GET /sshkeys/{user}

获得指定用户的所有公钥
### 权限要求
管理员权限或者密钥持有者
### 传入参数

### 接口返回值
- 200 密钥对象列表

### 请求参数

|名称|位置|类型|必选|中文名|说明|
|---|---|---|---|---|---|
|user|path|integer| 是 ||none|

> 返回示例

> 200 Response

```json
[
  {
    "id": 0,
    "userId": 0,
    "key": "string"
  }
]
```

### 返回结果

|状态码|状态码含义|说明|数据模型|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|成功|Inline|

### 返回数据结构

状态码 **200**

|名称|类型|必选|约束|中文名|说明|
|---|---|---|---|---|---|
|*anonymous*|[[Key](#schemakey)]|false|none||none|
|» 公钥|[Key](#schemakey)|false|none|公钥|none|
|»» id|integer|true|none||none|
|»» userId|integer|true|none||none|
|»» key|string|true|none||none|

## POST 为指定的用户创建一个公钥

POST /sshkeys/{user}

为指定的用户创建一个密钥
### 权限要求
管理员权限或者密钥持有者本人
### 传入参数
请求体中的用户id需和请求路径中的相同
### 接口返回值
- 201 创建成功
- 400 请求非法

> Body 请求参数

```json
{
  "id": 0,
  "userId": 0,
  "key": "string"
}
```

### 请求参数

|名称|位置|类型|必选|中文名|说明|
|---|---|---|---|---|---|
|user|path|integer| 是 ||none|
|body|body|object| 否 ||none|
|» id|body|integer| 否 ||none|
|» userId|body|integer| 是 ||none|
|» key|body|string| 否 ||可选，如置空表示服务器生成，反之为自定义|

> 返回示例

> 201 Response

```json
{
  "id": 0,
  "userId": 0,
  "key": "string"
}
```

### 返回结果

|状态码|状态码含义|说明|数据模型|
|---|---|---|---|
|201|[Created](https://tools.ietf.org/html/rfc7231#section-6.3.2)|成功|[Key](#schemakey)|

## GET 获得一个指定的公钥

GET /sshkeys/{user}/{id}

获得一个指定的密钥
### 权限要求
管理员权限或者为密钥持有者
### 传入参数
请求密钥的所有者必须为路径中的用户

### 接口返回值
- 200 密钥
- 400 请求非法
- 404 请求密钥不存在

### 请求参数

|名称|位置|类型|必选|中文名|说明|
|---|---|---|---|---|---|
|user|path|integer| 是 ||none|
|id|path|integer| 是 ||none|

> 返回示例

> 200 Response

```json
{
  "id": 0,
  "userId": 0,
  "key": "string"
}
```

### 返回结果

|状态码|状态码含义|说明|数据模型|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|成功|[Key](#schemakey)|

## DELETE 删除一个指定的公钥

DELETE /sshkeys/{user}/{id}

删除一个已经存在的用户
### 权限要求
管理员权限或者密钥持有者本人
### 传入参数
要求密钥持有者和请求路径中的用户相同
### 接口返回值
- 204 删除成功
- 400 请求非法

### 请求参数

|名称|位置|类型|必选|中文名|说明|
|---|---|---|---|---|---|
|user|path|integer| 是 ||none|
|id|path|integer| 是 ||none|

> 返回示例

> 204 Response

### 返回结果

|状态码|状态码含义|说明|数据模型|
|---|---|---|---|
|204|[No Content](https://tools.ietf.org/html/rfc7231#section-6.3.5)|删除成功|Inline|

### 返回数据结构

# 服务器用户关系管理

## GET 获得服务器用户关系列表

GET /relation

获得服务器和用户之间的关系列表
### 权限要求
登录用户
### 传入参数

### 接口返回值
- 200 关系列表

### 请求参数

|名称|位置|类型|必选|中文名|说明|
|---|---|---|---|---|---|
|user|query|integer| 否 ||选择指定用户|
|server|query|integer| 否 ||选择指定服务器|

> 返回示例

> 200 Response

```json
[
  {
    "id": 0,
    "userId": 0,
    "serverId": 0
  }
]
```

### 返回结果

|状态码|状态码含义|说明|数据模型|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|成功|Inline|

### 返回数据结构

状态码 **200**

|名称|类型|必选|约束|中文名|说明|
|---|---|---|---|---|---|
|*anonymous*|[[UserServerRelation](#schemauserserverrelation)]|false|none||none|
|» 用户服务器关系|[UserServerRelation](#schemauserserverrelation)|false|none|用户服务器关系|none|
|»» id|integer|true|none||none|
|»» userId|integer|true|none||none|
|»» serverId|integer|true|none||none|

## POST 创建用户服务器关系

POST /relation

创建一条用户和管理员权限
### 权限要求
管理员权限
### 传入参数
不能在数据库中重复创建
### 接口返回值
- 201 创建成功
- 400 非法请求

> Body 请求参数

```json
{
  "id": 0,
  "userId": 0,
  "serverId": 0
}
```

### 请求参数

|名称|位置|类型|必选|中文名|说明|
|---|---|---|---|---|---|
|body|body|object| 否 ||none|
|» id|body|integer| 否 ||none|
|» userId|body|integer| 是 ||none|
|» serverId|body|integer| 是 ||none|

> 返回示例

> 201 Response

```json
{
  "id": 0,
  "userId": 0,
  "serverId": 0
}
```

### 返回结果

|状态码|状态码含义|说明|数据模型|
|---|---|---|---|
|201|[Created](https://tools.ietf.org/html/rfc7231#section-6.3.2)|成功|[UserServerRelation](#schemauserserverrelation)|

## GET 获得单个关系

GET /relation/{id}

获得单个关系
### 权限要求
登录用户
### 传入参数

### 接口返回值
- 200 关系数据对象
- 404 请求对象不存在

### 请求参数

|名称|位置|类型|必选|中文名|说明|
|---|---|---|---|---|---|
|id|path|integer| 是 ||none|

> 返回示例

> 200 Response

```json
{
  "id": 0,
  "userId": 0,
  "serverId": 0
}
```

### 返回结果

|状态码|状态码含义|说明|数据模型|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|成功|[UserServerRelation](#schemauserserverrelation)|

## DELETE 删除指定关系

DELETE /relation/{id}

删除一条指定的关心
### 权限要求
管理员权限
### 传入参数

### 接口返回值
- 204 删除成功
- 404 删除对象不存在

### 请求参数

|名称|位置|类型|必选|中文名|说明|
|---|---|---|---|---|---|
|id|path|integer| 是 ||none|

> 返回示例

> 204 Response

### 返回结果

|状态码|状态码含义|说明|数据模型|
|---|---|---|---|
|204|[No Content](https://tools.ietf.org/html/rfc7231#section-6.3.5)|删除成功|Inline|

### 返回数据结构

# 数据模型

<h2 id="tocS_UserServerRelation">UserServerRelation</h2>

<a id="schemauserserverrelation"></a>
<a id="schema_UserServerRelation"></a>
<a id="tocSuserserverrelation"></a>
<a id="tocsuserserverrelation"></a>

```json
{
  "id": 0,
  "userId": 0,
  "serverId": 0
}

```

用户服务器关系

### 属性

|名称|类型|必选|约束|中文名|说明|
|---|---|---|---|---|---|
|id|integer|true|none||none|
|userId|integer|true|none||none|
|serverId|integer|true|none||none|

<h2 id="tocS_Key">Key</h2>

<a id="schemakey"></a>
<a id="schema_Key"></a>
<a id="tocSkey"></a>
<a id="tocskey"></a>

```json
{
  "id": 0,
  "userId": 0,
  "key": "string"
}

```

公钥

### 属性

|名称|类型|必选|约束|中文名|说明|
|---|---|---|---|---|---|
|id|integer|true|none||none|
|userId|integer|true|none||none|
|key|string|true|none||none|

<h2 id="tocS_Server">Server</h2>

<a id="schemaserver"></a>
<a id="schema_Server"></a>
<a id="tocSserver"></a>
<a id="tocsserver"></a>

```json
{
  "id": 0,
  "name": "string",
  "token": "string"
}

```

服务器

### 属性

|名称|类型|必选|约束|中文名|说明|
|---|---|---|---|---|---|
|id|integer|true|none||none|
|name|string|true|none||none|
|token|string|true|none||none|

<h2 id="tocS_User">User</h2>

<a id="schemauser"></a>
<a id="schema_User"></a>
<a id="tocSuser"></a>
<a id="tocsuser"></a>

```json
{
  "id": 0,
  "name": "string",
  "emailAddress": "string",
  "password": "string",
  "permission": 0
}

```

用户

### 属性

|名称|类型|必选|约束|中文名|说明|
|---|---|---|---|---|---|
|id|integer|true|none||none|
|name|string|true|none||none|
|emailAddress|string|true|none||none|
|password|string|true|none||none|
|permission|integer|true|none||none|

