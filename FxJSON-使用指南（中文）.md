# FxJSON Wiki - 完整文档

## 目录

1. [简介](#简介)
2. [安装与设置](#安装与设置)
3. [核心概念](#核心概念)
4. [性能优化](#性能优化)
5. [高级特性](#高级特性)
6. [最佳实践](#最佳实践)
7. [错误处理](#错误处理)
8. [故障排除](#故障排除)
9. [迁移指南](#迁移指南)
10. [API参考](#api参考)

## 简介
- [快速入门](#快速入门)
- [核心概念](#核心概念)
- [基础操作](#基础操作)
- [高级特性](#高级特性)
- [性能优化](#性能优化)
- [实战案例](#实战案例)
- [问题排查](#问题排查)
- [最佳实践](#最佳实践)

## FxJSON 是什么？

FxJSON 是一个为 Go 语言设计的高性能 JSON 解析库。可以把它想象成标准 JSON 库的增强版 - 它被设计得更快、更省内存、更易用。

### 为什么选择 FxJSON？

```go
// 传统方式使用 encoding/json
type User struct {
    Name string `json:"name"`
    Age  int    `json:"age"`
}

data := []byte(`{"name":"Alice","age":30}`)
var user User
json.Unmarshal(data, &user) // 慢，大量内存分配

// FxJSON 方式 - 快得多！
node := fxjson.FromBytes(data)
name := node.Get("name").StringOr("Unknown") // 简洁快速
age := node.Get("age").IntOr(0)              // 带默认值！
```

## 快速入门

### 安装

```bash
# 只需一条命令即可开始
go get github.com/icloudza/fxjson
```

### 你的第一个 FxJSON 程序

```go
package main

import (
    "fmt"
    "github.com/icloudza/fxjson"
)

func main() {
    // 让我们解析一些 JSON！
    jsonData := []byte(`{
        "message": "你好，世界！",
        "timestamp": 1234567890,
        "success": true
    }`)
    
    // 从 JSON 字节创建节点
    node := fxjson.FromBytes(jsonData)
    
    // 提取值 - 就是这么简单！
    message := node.Get("message").StringOr("没有消息")
    timestamp := node.Get("timestamp").IntOr(0)
    success := node.Get("success").BoolOr(false)
    
    fmt.Printf("消息: %s 时间 %d (成功: %v)\n", 
               message, timestamp, success)
}
```

## 核心概念

### 1. Node - 你的 JSON 瑞士军刀

`Node` 是 FxJSON 的核心类型。它代表任何 JSON 值 - 对象、数组、字符串、数字、布尔值或 null。

```go
// Node 可以是 JSON 中的任何内容
jsonData := []byte(`{
    "string": "你好",
    "number": 42,
    "boolean": true,
    "null": null,
    "array": [1, 2, 3],
    "object": {"nested": "值"}
}`)

node := fxjson.FromBytes(jsonData)

// 每个 Get() 返回另一个 Node
stringNode := node.Get("string")   // 代表 "你好" 的 Node
numberNode := node.Get("number")   // 代表 42 的 Node
arrayNode := node.Get("array")     // 代表 [1,2,3] 的 Node
objectNode := node.Get("object")   // 代表 {"nested":"值"} 的 Node
```

### 2. 安全的值提取

FxJSON 提供两种提取值的方式：

```go
// 方式 1：传统的错误处理
value, err := node.Get("key").String()
if err != nil {
    // 处理错误
    value = "默认值"
}

// 方式 2：现代的默认值方式（推荐！）
value := node.Get("key").StringOr("默认值") // 简洁、简单、安全
```

### 3. 路径导航

轻松导航复杂的 JSON 结构：

```go
jsonData := []byte(`{
    "user": {
        "profile": {
            "address": {
                "city": "北京"
            }
        }
    }
}`)

node := fxjson.FromBytes(jsonData)

// 不用多次 Get() 调用
city1 := node.Get("user").Get("profile").Get("address").Get("city").StringOr("")

// 使用 GetPath() 让代码更清晰
city2 := node.GetPath("user.profile.address.city").StringOr("")

// 在路径中访问数组元素
jsonData2 := []byte(`{"users": [{"name": "张三"}, {"name": "李四"}]}`)
node2 := fxjson.FromBytes(jsonData2)
secondUser := node2.GetPath("users[1].name").StringOr("") // "李四"
```

## 基础操作

### 处理对象

```go
// 示例数据：用户信息
userJSON := []byte(`{
    "id": 12345,
    "username": "alice_wonder",
    "email": "alice@example.com",
    "profile": {
        "firstName": "Alice",
        "lastName": "Wonder",
        "age": 28,
        "interests": ["编程", "阅读", "徒步"]
    },
    "settings": {
        "theme": "dark",
        "notifications": true,
        "language": "zh"
    }
}`)

user := fxjson.FromBytes(userJSON)

// 基本字段访问
username := user.Get("username").StringOr("匿名")
email := user.Get("email").StringOr("")

// 嵌套字段访问
firstName := user.Get("profile").Get("firstName").StringOr("")
// 或使用路径让代码更清晰
lastName := user.GetPath("profile.lastName").StringOr("")

// 检查字段是否存在
if user.HasKey("email") {
    fmt.Println("用户有邮箱")
}

// 获取对象的所有键
settingsKeys := user.Get("settings").GetAllKeys()
// 结果: ["theme", "notifications", "language"]

// 转换为 Go map 便于操作
settingsMap := user.Get("settings").ToMap()
for key, value := range settingsMap {
    fmt.Printf("%s: %v\n", key, value.Raw())
}
```

### 处理数组

```go
// 示例数据：购物车
cartJSON := []byte(`{
    "items": [
        {"id": 1, "name": "笔记本电脑", "price": 6999.99, "qty": 1},
        {"id": 2, "name": "鼠标", "price": 199.99, "qty": 2},
        {"id": 3, "name": "键盘", "price": 599.99, "qty": 1}
    ],
    "discounts": [10, 15, 5],
    "tags": ["电子产品", "电脑", "配件"]
}`)

cart := fxjson.FromBytes(cartJSON)
items := cart.Get("items")

// 获取数组长度
itemCount := items.Len() // 3

// 通过索引访问
firstItem := items.Index(0)
firstItemName := firstItem.Get("name").StringOr("")

// 遍历数组 - 快速方式！
var totalPrice float64
items.ArrayForEach(func(index int, item fxjson.Node) bool {
    price := item.Get("price").FloatOr(0)
    qty := item.Get("qty").IntOr(1)
    totalPrice += price * float64(qty)
    
    fmt.Printf("商品 %d: %s - ¥%.2f x %d\n", 
               index+1, 
               item.Get("name").StringOr(""),
               price, qty)
    
    return true // 继续遍历
})

// 数组操作
discounts := cart.Get("discounts")
firstDiscount := discounts.First()       // 第一个元素
lastDiscount := discounts.Last()         // 最后一个元素
topTwo := discounts.Slice(0, 2)         // 前两个元素

// 转换为 Go 切片
if discountSlice, err := discounts.ToIntSlice(); err == nil {
    maxDiscount := int64(0)
    for _, d := range discountSlice {
        if d > maxDiscount {
            maxDiscount = d
        }
    }
    fmt.Printf("最大折扣: %d%%\n", maxDiscount)
}
```

### 类型检查和转换

```go
// 混合类型 JSON
mixedJSON := []byte(`{
    "string": "你好",
    "integer": 42,
    "float": 3.14,
    "boolean": true,
    "null": null,
    "array": [1, 2, 3],
    "object": {"key": "值"}
}`)

node := fxjson.FromBytes(mixedJSON)

// 转换前检查类型
fields := []string{"string", "integer", "float", "boolean", "null", "array", "object"}

for _, field := range fields {
    n := node.Get(field)
    
    // 多种检查类型的方式
    switch {
    case n.IsString():
        fmt.Printf("%s 是字符串: %s\n", field, n.StringOr(""))
    case n.IsNumber():
        // 数字可以是整数或浮点数
        if n.IsInteger() {
            fmt.Printf("%s 是整数: %d\n", field, n.IntOr(0))
        } else {
            fmt.Printf("%s 是浮点数: %.2f\n", field, n.FloatOr(0))
        }
    case n.IsBool():
        fmt.Printf("%s 是布尔值: %v\n", field, n.BoolOr(false))
    case n.IsNull():
        fmt.Printf("%s 是 null\n", field)
    case n.IsArray():
        fmt.Printf("%s 是数组，有 %d 个元素\n", field, n.Len())
    case n.IsObject():
        fmt.Printf("%s 是对象，键: %v\n", field, n.GetAllKeys())
    }
}

// 带默认值的安全类型转换
anyValue := node.Get("unknown_field")
safeString := anyValue.StringOr("默认值")    // 不会崩溃
safeInt := anyValue.IntOr(0)                // 安全带默认值
safeFloat := anyValue.FloatOr(0.0)          // 总是安全
safeBool := anyValue.BoolOr(false)          // 没有错误！
```

## 高级特性

### 1. 数据验证 - 内置验证器

```go
// 用户注册数据
registrationJSON := []byte(`{
    "email": "user@example.com",
    "alternativeEmail": "invalid-email",
    "website": "https://example.com",
    "ipAddress": "192.168.1.100",
    "phone": "+86138001380000",
    "userId": "550e8400-e29b-41d4-a716-446655440000"
}`)

reg := fxjson.FromBytes(registrationJSON)

// 邮箱验证
if reg.Get("email").IsValidEmail() {
    fmt.Println("✅ 主邮箱有效")
}

if !reg.Get("alternativeEmail").IsValidEmail() {
    fmt.Println("❌ 备用邮箱无效")
}

// URL 验证
if reg.Get("website").IsValidURL() {
    fmt.Println("✅ 网站 URL 有效")
}

// IP 地址验证
if reg.Get("ipAddress").IsValidIPv4() {
    fmt.Println("✅ IPv4 地址有效")
}

// 电话验证（E.164 格式）
if reg.Get("phone").IsValidPhone() {
    fmt.Println("✅ 电话号码有效")
}

// UUID 验证
if reg.Get("userId").IsValidUUID() {
    fmt.Println("✅ 用户 ID 是有效的 UUID")
}

// 自定义验证逻辑
password := reg.Get("password").StringOr("")
if len(password) < 8 {
    fmt.Println("❌ 密码太短")
}
```

### 2. 批量操作 - 高效处理多个字段

```go
// 包含多个字段的订单数据
orderJSON := []byte(`{
    "order": {
        "id": "ORD-2024-001",
        "customer": {
            "id": "CUST-123",
            "name": "张三",
            "email": "zhang@example.com",
            "phone": "+86138001380000",
            "address": {
                "street": "中关村大街1号",
                "city": "北京",
                "country": "中国"
            }
        },
        "items": [
            {"sku": "LAPTOP-01", "qty": 1, "price": 6999.99},
            {"sku": "MOUSE-02", "qty": 2, "price": 199.99}
        ],
        "totals": {
            "subtotal": 7399.97,
            "tax": 666.00,
            "shipping": 20.00,
            "total": 8085.97
        }
    }
}`)

order := fxjson.FromBytes(orderJSON)

// 一次获取多个值 - 超高效！
values := order.GetMultiple(
    "order.id",
    "order.customer.name",
    "order.customer.email",
    "order.totals.total",
)

// 用默认值提取所有值
orderId := values[0].StringOr("N/A")
customerName := values[1].StringOr("访客")
customerEmail := values[2].StringOr("")
totalAmount := values[3].FloatOr(0.0)

fmt.Printf("订单 %s 客户 %s (¥%.2f)\n", orderId, customerName, totalAmount)

// 检查是否所有必需字段都存在
requiredFields := []string{
    "order.id",
    "order.customer.id",
    "order.customer.email",
    "order.items",
    "order.totals.total",
}

if order.HasAllPaths(requiredFields...) {
    fmt.Println("✅ 所有必需字段都存在")
} else {
    fmt.Println("❌ 缺少必需字段")
}

// 检查客户是否有任何联系方式
contactMethods := []string{
    "order.customer.email",
    "order.customer.phone",
    "order.customer.mobile",
    "order.customer.fax",
}

if order.HasAnyPath(contactMethods...) {
    fmt.Println("✅ 客户至少有一种联系方式")
}
```

### 3. 搜索和过滤 - 找到你需要的

```go
// 产品目录
catalogJSON := []byte(`{
    "products": [
        {"id": 1, "name": "笔记本电脑", "category": "电子产品", "price": 6999, "inStock": true},
        {"id": 2, "name": "办公桌", "category": "家具", "price": 1299, "inStock": true},
        {"id": 3, "name": "显示器", "category": "电子产品", "price": 2399, "inStock": false},
        {"id": 4, "name": "办公椅", "category": "家具", "price": 899, "inStock": true},
        {"id": 5, "name": "键盘", "category": "电子产品", "price": 399, "inStock": true}
    ]
}`)

catalog := fxjson.FromBytes(catalogJSON)
products := catalog.Get("products")

// 查找第一个电子产品
_, firstElectronics, found := products.FindInArray(func(idx int, product fxjson.Node) bool {
    return product.Get("category").StringOr("") == "电子产品"
})

if found {
    name := firstElectronics.Get("name").StringOr("")
    price := firstElectronics.Get("price").IntOr(0)
    fmt.Printf("第一个电子产品: %s (¥%d)\n", name, price)
}

// 过滤所有有货的产品
inStockProducts := products.FilterArray(func(idx int, product fxjson.Node) bool {
    return product.Get("inStock").BoolOr(false)
})

fmt.Printf("有货产品: %d 个\n", len(inStockProducts))
for _, product := range inStockProducts {
    fmt.Printf("- %s\n", product.Get("name").StringOr(""))
}

// 统计价格低于 3000 的产品
affordableCount := products.CountIf(func(idx int, product fxjson.Node) bool {
    return product.Get("price").IntOr(0) < 3000
})
fmt.Printf("实惠产品 (< ¥3000): %d 个\n", affordableCount)

// 检查所有产品是否都有必需字段
allValid := products.AllMatch(func(idx int, product fxjson.Node) bool {
    return product.HasKey("id") && 
           product.HasKey("name") && 
           product.HasKey("price")
})

if allValid {
    fmt.Println("✅ 所有产品都有必需字段")
}

// 检查是否有产品缺货
hasOutOfStock := products.AnyMatch(func(idx int, product fxjson.Node) bool {
    return !product.Get("inStock").BoolOr(true)
})

if hasOutOfStock {
    fmt.Println("⚠️ 有些产品缺货")
}
```

### 4. 深度遍历 - 遍历整个树

```go
// 复杂嵌套结构
companyJSON := []byte(`{
    "company": {
        "name": "科技公司",
        "departments": [
            {
                "name": "工程部",
                "teams": [
                    {
                        "name": "后端组",
                        "members": [
                            {"name": "张三", "role": "组长"},
                            {"name": "李四", "role": "高级工程师"}
                        ]
                    },
                    {
                        "name": "前端组",
                        "members": [
                            {"name": "王五", "role": "高级工程师"},
                            {"name": "赵六", "role": "初级工程师"}
                        ]
                    }
                ]
            },
            {
                "name": "市场部",
                "teams": [
                    {
                        "name": "数字营销",
                        "members": [
                            {"name": "钱七", "role": "经理"}
                        ]
                    }
                ]
            }
        ]
    }
}`)

company := fxjson.FromBytes(companyJSON)

// 遍历整个 JSON 结构
fmt.Println("公司结构:")
company.Walk(func(path string, node fxjson.Node) bool {
    // 只打印叶子节点（实际值）
    if node.IsScalar() {
        indent := strings.Count(path, ".") + strings.Count(path, "[")
        fmt.Printf("%s%s = %v\n", 
                   strings.Repeat("  ", indent), 
                   path, 
                   node.Raw())
    }
    return true // 继续遍历
})

// 统计所有员工
employeeCount := 0
company.Walk(func(path string, node fxjson.Node) bool {
    if strings.Contains(path, "members[") && strings.HasSuffix(path, ".name") {
        employeeCount++
    }
    return true
})
fmt.Printf("\n员工总数: %d\n", employeeCount)

// 查找所有团队名称
var teamNames []string
company.Walk(func(path string, node fxjson.Node) bool {
    if strings.Contains(path, "teams[") && strings.HasSuffix(path, ".name") {
        if name, err := node.String(); err == nil {
            teamNames = append(teamNames, name)
        }
    }
    return true
})
fmt.Printf("团队: %v\n", teamNames)
```

### 5. 字符串操作 - 内置文本处理

```go
// 文章元数据
articleJSON := []byte(`{
    "title": "  Go 编程入门教程  ",
    "slug": "intro-to-go",
    "description": "学习 Go 编程语言的基础知识",
    "tags": "golang,编程,教程",
    "url": "https://example.com/articles/intro-to-go",
    "filename": "intro_to_go.pdf"
}`)

article := fxjson.FromBytes(articleJSON)

// 字符串处理
title := article.Get("title")
trimmedTitle, _ := title.Trim()           // 去除空白
upperTitle, _ := title.ToUpper()          // 转换为大写
lowerTitle, _ := title.ToLower()          // 转换为小写

fmt.Printf("原始: '%s'\n", title.StringOr(""))
fmt.Printf("去空白: '%s'\n", trimmedTitle)
fmt.Printf("大写: '%s'\n", upperTitle)
fmt.Printf("小写: '%s'\n", lowerTitle)

// 字符串检查
url := article.Get("url")
if url.Contains("example.com") {
    fmt.Println("✅ URL 来自 example.com")
}

if url.StartsWith("https://") {
    fmt.Println("✅ URL 使用 HTTPS")
}

filename := article.Get("filename")
if filename.EndsWith(".pdf") {
    fmt.Println("✅ 文件是 PDF")
}

// 处理标签
tags := article.Get("tags").StringOr("")
tagList := strings.Split(tags, ",")
fmt.Printf("标签: %v\n", tagList)
```

### 6. 对象操作 - 合并、选择和排除

```go
// 配置管理
defaultConfigJSON := []byte(`{
    "database": {
        "host": "localhost",
        "port": 5432,
        "name": "myapp",
        "pool": 10
    },
    "cache": {
        "enabled": true,
        "ttl": 3600
    },
    "logging": {
        "level": "info",
        "format": "json"
    }
}`)

userConfigJSON := []byte(`{
    "database": {
        "host": "db.production.com",
        "port": 5432,
        "user": "admin",
        "password": "secret"
    },
    "cache": {
        "ttl": 7200
    }
}`)

defaultConfig := fxjson.FromBytes(defaultConfigJSON)
userConfig := fxjson.FromBytes(userConfigJSON)

// 合并配置（用户配置覆盖默认值）
dbDefaults := defaultConfig.Get("database")
dbUser := userConfig.Get("database")
finalDb := dbDefaults.Merge(dbUser)

// 只选择安全字段（排除敏感数据）
safeDb := dbUser.Pick("host", "port", "name")
fmt.Println("可以记录的:", safeDb)

// 排除敏感字段
publicDb := dbUser.Omit("password", "user")
fmt.Println("公开配置:", publicDb)

// 复杂合并场景
baseSettings := fxjson.FromBytes([]byte(`{
    "theme": "light",
    "language": "zh",
    "notifications": {
        "email": true,
        "push": false,
        "sms": false
    }
}`))

userSettings := fxjson.FromBytes([]byte(`{
    "theme": "dark",
    "notifications": {
        "push": true
    }
}`))

// 合并保留结构
finalSettings := baseSettings.Merge(userSettings)
// 结果: theme="dark", language="zh", notifications={email:true, push:true, sms:false}
```

## 性能优化

### 1. 高性能遍历

```go
// 大数据集
largeJSON := []byte(`{
    "users": [
        {"id": 1, "name": "用户1", "score": 85, "active": true},
        {"id": 2, "name": "用户2", "score": 92, "active": false},
        // ... 想象有数千个 ...
    ]
}`)

data := fxjson.FromBytes(largeJSON)
users := data.Get("users")

// 不要这样做 - 创建中间节点
var totalScore int64
for i := 0; i < users.Len(); i++ {
    user := users.Index(i) // 每次创建新节点
    score := user.Get("score").IntOr(0)
    totalScore += score
}

// 应该这样做 - 零分配！
var betterTotalScore int64
users.ArrayForEach(func(index int, user fxjson.Node) bool {
    betterTotalScore += user.Get("score").IntOr(0)
    return true // 继续遍历
})

// 对于对象，使用 ForEach 获得最大速度
userObj := users.Index(0)
userObj.ForEach(func(key string, value fxjson.Node) bool {
    // 零分配处理每个字段
    fmt.Printf("%s: %s\n", key, value.Raw())
    return true
})
```

### 2. 高效的结构体解码

```go
type User struct {
    ID       int      `json:"id"`
    Username string   `json:"username"`
    Email    string   `json:"email"`
    Tags     []string `json:"tags"`
    Profile  struct {
        Bio      string `json:"bio"`
        Location string `json:"location"`
    } `json:"profile"`
}

userJSON := []byte(`{
    "id": 123,
    "username": "johndoe",
    "email": "john@example.com",
    "tags": ["开发者", "gopher"],
    "profile": {
        "bio": "Go 爱好者",
        "location": "北京"
    }
}`)

// 好 - 基于 Node 的解码
node := fxjson.FromBytes(userJSON)
var user1 User
err := node.Decode(&user1)

// 更好 - 直接解码
var user2 User
err = fxjson.DecodeStruct(userJSON, &user2)

// 最好 - 超快解码
var user3 User
err = fxjson.DecodeStructFast(userJSON, &user3)

// 性能比较：
// node.Decode()        - 1x 速度（基线）
// DecodeStruct()       - 1.5x 速度
// DecodeStructFast()   - 2x 速度
```

### 3. 缓存重复解析

```go
import (
    "time"
    "github.com/icloudza/fxjson"
)

// 为频繁解析的 JSON 启用缓存
cache := fxjson.NewMemoryCache(100) // 缓存最多 100 项
fxjson.EnableCaching(cache)

// 第一次解析 - 进入缓存
start := time.Now()
node1 := fxjson.FromBytesWithCache(userJSON, 5*time.Minute)
firstTime := time.Since(start)

// 第二次解析 - 从缓存（快得多！）
start = time.Now()
node2 := fxjson.FromBytesWithCache(userJSON, 5*time.Minute)
cachedTime := time.Since(start)

fmt.Printf("第一次解析: %v\n", firstTime)
fmt.Printf("缓存解析: %v (快 %.1f 倍)\n", 
           cachedTime, float64(firstTime)/float64(cachedTime))

// 检查缓存统计
stats := cache.Stats()
fmt.Printf("缓存命中率: %.1f%%\n", stats.HitRate*100)

// 完成后禁用缓存
fxjson.DisableCaching()
```

## 实战案例

### 案例 1：REST API 响应处理器

```go
// 典型的 API 响应
type APIResponse struct {
    Success bool        `json:"success"`
    Data    interface{} `json:"data"`
    Error   *string     `json:"error"`
    Meta    struct {
        Page    int `json:"page"`
        PerPage int `json:"per_page"`
        Total   int `json:"total"`
    } `json:"meta"`
}

func handleAPIResponse(responseBody []byte) {
    node := fxjson.FromBytes(responseBody)
    
    // 快速成功检查
    if !node.Get("success").BoolOr(false) {
        errorMsg := node.Get("error").StringOr("未知错误")
        log.Printf("API 错误: %s", errorMsg)
        return
    }
    
    // 根据类型处理数据
    data := node.Get("data")
    
    if data.IsArray() {
        // 处理列表响应
        fmt.Printf("收到 %d 项\n", data.Len())
        
        data.ArrayForEach(func(i int, item fxjson.Node) bool {
            // 处理每一项
            id := item.Get("id").IntOr(0)
            name := item.Get("name").StringOr("")
            fmt.Printf("项目 %d: %s\n", id, name)
            return true
        })
        
    } else if data.IsObject() {
        // 处理单项响应
        id := data.Get("id").IntOr(0)
        fmt.Printf("单项 ID: %d\n", id)
    }
    
    // 检查分页
    if node.HasKey("meta") {
        currentPage := node.GetPath("meta.page").IntOr(1)
        totalPages := node.GetPath("meta.total").IntOr(0) / 
                     node.GetPath("meta.per_page").IntOr(10)
        
        fmt.Printf("第 %d 页，共 %d 页\n", currentPage, totalPages)
    }
}
```

### 案例 2：配置文件管理器

```go
type AppConfig struct {
    Server struct {
        Host string
        Port int
        SSL  bool
    }
    Database struct {
        Driver   string
        Host     string
        Port     int
        Name     string
        User     string
        Password string
        Pool     int
    }
    Features map[string]bool
}

func loadConfig(env string) (*AppConfig, error) {
    // 加载基础配置
    baseConfig, err := os.ReadFile("config/base.json")
    if err != nil {
        return nil, err
    }
    
    // 加载环境特定配置
    envConfig, err := os.ReadFile(fmt.Sprintf("config/%s.json", env))
    if err != nil {
        // 环境配置是可选的
        envConfig = []byte("{}")
    }
    
    // 解析配置
    base := fxjson.FromBytes(baseConfig)
    envSpecific := fxjson.FromBytes(envConfig)
    
    // 合并配置
    // 环境特定值覆盖基础值
    final := base.Merge(envSpecific)
    
    // 验证必需字段
    requiredFields := []string{
        "server.host",
        "server.port",
        "database.driver",
        "database.host",
        "database.name",
    }
    
    for _, field := range requiredFields {
        if !final.HasKey(field) {
            return nil, fmt.Errorf("缺少必需字段: %s", field)
        }
    }
    
    // 解码到结构体
    var config AppConfig
    if err := final.Decode(&config); err != nil {
        return nil, err
    }
    
    // 为可选字段应用默认值
    if config.Database.Pool == 0 {
        config.Database.Pool = 10 // 默认连接池大小
    }
    
    if config.Server.Port == 0 {
        config.Server.Port = 8080 // 默认端口
    }
    
    return &config, nil
}
```

### 案例 3：数据迁移工具

```go
// 将旧格式迁移到新格式
func migrateUserData(oldJSON []byte) ([]byte, error) {
    old := fxjson.FromBytes(oldJSON)
    
    // 构建新结构
    newData := map[string]interface{}{
        "version": "2.0",
        "user": map[string]interface{}{
            "id":       old.Get("user_id").IntOr(0),
            "username": old.Get("user_name").StringOr(""),
            "email":    old.Get("email_address").StringOr(""),
            "profile": map[string]interface{}{
                "firstName": old.Get("first_name").StringOr(""),
                "lastName":  old.Get("last_name").StringOr(""),
                "avatar":    old.Get("profile_pic").StringOr(""),
                "bio":       old.Get("about").StringOr(""),
            },
            "settings": map[string]interface{}{
                "notifications": map[string]interface{}{
                    "email": old.Get("email_notifications").BoolOr(true),
                    "push":  old.Get("push_notifications").BoolOr(false),
                },
                "privacy": map[string]interface{}{
                    "profileVisible": old.Get("public_profile").BoolOr(true),
                    "showEmail":      old.Get("show_email").BoolOr(false),
                },
            },
            "metadata": map[string]interface{}{
                "createdAt":  old.Get("created_date").StringOr(""),
                "modifiedAt": old.Get("modified_date").StringOr(""),
                "lastLogin":  old.Get("last_login").StringOr(""),
            },
        },
    }
    
    // 不同地处理数组
    if old.HasKey("tags") {
        tags := old.Get("tags")
        if tags.IsString() {
            // 旧格式：逗号分隔的字符串
            tagStr := tags.StringOr("")
            newData["user"].(map[string]interface{})["tags"] = strings.Split(tagStr, ",")
        } else if tags.IsArray() {
            // 已经是新格式
            if tagSlice, err := tags.ToStringSlice(); err == nil {
                newData["user"].(map[string]interface{})["tags"] = tagSlice
            }
        }
    }
    
    // 转换回 JSON
    return json.Marshal(newData)
}
```

### 案例 4：日志分析器

```go
// 分析 JSON 日志
func analyzeJSONLogs(logData []byte) {
    // 假设每行是一个 JSON 对象
    lines := strings.Split(string(logData), "\n")
    
    var (
        errorCount   int
        warnCount    int
        infoCount    int
        totalLatency float64
        requests     int
    )
    
    errorMessages := make(map[string]int)
    
    for _, line := range lines {
        if line == "" {
            continue
        }
        
        log := fxjson.FromBytes([]byte(line))
        
        // 统计日志级别
        level := log.Get("level").StringOr("")
        switch level {
        case "ERROR":
            errorCount++
            // 跟踪错误消息
            msg := log.Get("message").StringOr("")
            errorMessages[msg]++
        case "WARN":
            warnCount++
        case "INFO":
            infoCount++
        }
        
        // 分析性能指标
        if log.HasKey("latency") {
            latency := log.Get("latency").FloatOr(0)
            totalLatency += latency
            requests++
        }
        
        // 检查特定模式
        if log.Get("status").IntOr(0) >= 500 {
            fmt.Printf("服务器错误在 %s: %s\n",
                log.Get("timestamp").StringOr(""),
                log.Get("message").StringOr(""))
        }
    }
    
    // 打印摘要
    fmt.Printf("\n=== 日志分析摘要 ===\n")
    fmt.Printf("总日志数: %d\n", len(lines))
    fmt.Printf("错误: %d, 警告: %d, 信息: %d\n", 
               errorCount, warnCount, infoCount)
    
    if requests > 0 {
        avgLatency := totalLatency / float64(requests)
        fmt.Printf("平均延迟: %.2fms\n", avgLatency)
    }
    
    if len(errorMessages) > 0 {
        fmt.Printf("\n高频错误:\n")
        for msg, count := range errorMessages {
            if count > 1 {
                fmt.Printf("  - %s (出现 %d 次)\n", msg, count)
            }
        }
    }
}
```

## 问题排查

### 常见问题和解决方案

#### 1. 空字符串处理

```go
// 问题：空字符串可能导致问题
jsonData := []byte(`{"name": "", "description": null}`)
node := fxjson.FromBytes(jsonData)

// 解决方案：始终使用默认值
name := node.Get("name").StringOr("匿名")
description := node.Get("description").StringOr("无描述")

// 检查是否真的为空
if node.Get("name").IsEmpty() {
    fmt.Println("名称为空")
}
```

#### 2. 数字精度

```go
// 问题：浮点数精度
jsonData := []byte(`{"price": 19.99, "tax": 1.995}`)
node := fxjson.FromBytes(jsonData)

// 解决方案 1：使用 FloatString() 保留原始格式
priceStr, _ := node.Get("price").FloatString() // "19.99"

// 解决方案 2：计算时使用适当的舍入
price := node.Get("price").FloatOr(0)
tax := node.Get("tax").FloatOr(0)
total := math.Round((price+tax)*100) / 100 // 适当的舍入
```

#### 3. 嵌套 JSON 字符串

```go
// 问题：JSON 中的 JSON 字符串
jsonData := []byte(`{
    "data": "{\"nested\":\"值\",\"count\":42}"
}`)

// FxJSON 自动展开嵌套的 JSON！
node := fxjson.FromBytes(jsonData)
nested := node.Get("data").Get("nested").StringOr("") // 有效！
count := node.Get("data").Get("count").IntOr(0)       // 42
```

#### 4. 大数组

```go
// 问题：高效处理大数组
largeArray := []byte(`{"items": [/* 数千个项目 */]}`)

// 解决方案：使用流式方法
node := fxjson.FromBytes(largeArray)
items := node.Get("items")

// 批量处理
batchSize := 100
for i := 0; i < items.Len(); i += batchSize {
    end := i + batchSize
    if end > items.Len() {
        end = items.Len()
    }
    
    // 处理批次
    for j := i; j < end; j++ {
        item := items.Index(j)
        // 处理项目
    }
    
    // 可以在这里添加休眠以防止系统过载
    // time.Sleep(10 * time.Millisecond)
}
```

## JSON序列化 - 结构体转JSON

FxJSON 提供了强大的序列化功能，可以将 Go 结构体、切片、映射等数据类型高效地转换为 JSON。

### 1. 基本序列化

```go
package main

import (
    "fmt"
    "github.com/icloudza/fxjson"
)

// 定义用户结构体
type User struct {
    ID       int      `json:"id"`
    Name     string   `json:"name"`
    Email    string   `json:"email,omitempty"`
    IsActive bool     `json:"is_active"`
    Height   float64  `json:"height"`
    Tags     []string `json:"tags,omitempty"`
}

func main() {
    user := User{
        ID:       123,
        Name:     "张三",
        Email:    "zhangsan@example.com",
        IsActive: true,
        Height:   175.5,
        Tags:     []string{"开发者", "Go语言"},
    }
    
    // 基本序列化
    jsonBytes, err := fxjson.Marshal(user)
    if err != nil {
        panic(err)
    }
    fmt.Println("压缩JSON:", string(jsonBytes))
    
    // 美化序列化（带缩进）
    prettyJSON, err := fxjson.MarshalIndent(user, "", "  ")
    if err != nil {
        panic(err)
    }
    fmt.Println("美化JSON:\n", string(prettyJSON))
    
    // 直接序列化为字符串
    jsonStr, err := fxjson.MarshalToString(user)
    if err != nil {
        panic(err)
    }
    fmt.Println("JSON字符串:", jsonStr)
}
```

**输出:**

压缩JSON:
```json
{"id":123,"name":"张三","email":"zhangsan@example.com","is_active":true,"height":175.5,"tags":["开发者","Go语言"]}
```
美化JSON:
```json
{
  "id": 123,
  "name": "张三", 
  "email": "zhangsan@example.com",
  "is_active": true,
  "height": 175.5,
  "tags": [
    "开发者",
    "Go语言"
  ]
}
```

### 2. 序列化选项配置

```go
// 自定义序列化选项
opts := fxjson.SerializeOptions{
    Indent:          "    ",  // 4空格缩进
    EscapeHTML:      true,    // 转义HTML字符
    SortKeys:        true,    // 按键排序
    OmitEmpty:       true,    // 忽略空值
    FloatPrecision:  2,       // 浮点数精度为2位小数
    UseNumberString: false,   // 不使用字符串表示大数字
}

// 使用自定义选项序列化
customJSON, err := fxjson.MarshalWithOptions(user, opts)
if err != nil {
    panic(err)
}

// 预设选项
// 默认选项（压缩）
defaultJSON, _ := fxjson.MarshalWithOptions(user, fxjson.DefaultSerializeOptions)

// 美化选项（格式化）
prettyJSON, _ := fxjson.MarshalWithOptions(user, fxjson.PrettySerializeOptions)
```

### 3. 高性能序列化

```go
// 超快序列化（零分配，无错误处理）
fastJSON := fxjson.FastMarshal(user)
fmt.Println("快速序列化:", string(fastJSON))

// 专门针对结构体的快速序列化
structJSON, err := fxjson.MarshalStruct(user)
if err != nil {
    panic(err)
}

// 超快结构体序列化（无错误检查）
fastStructJSON := fxjson.MarshalStructFast(user)
```

### 4. 复杂结构体序列化

```go
// 复杂嵌套结构
type Company struct {
    ID          int64     `json:"id"`
    Name        string    `json:"name"`
    Employees   []User    `json:"employees"`
    Founded     time.Time `json:"founded"`
    IsPublic    bool      `json:"is_public"`
    Revenue     float64   `json:"revenue,omitempty"`
    Departments []string  `json:"departments,omitempty"`
    Metadata    map[string]interface{} `json:"metadata,omitempty"`
}

type User struct {
    ID       int      `json:"id"`
    Name     string   `json:"name"`
    Email    string   `json:"email,omitempty"`
    IsActive bool     `json:"is_active"`
    Address  *Address `json:"address,omitempty"`
    Tags     []string `json:"tags,omitempty"`
}

type Address struct {
    Street  string `json:"street"`
    City    string `json:"city"`
    Country string `json:"country"`
    ZipCode string `json:"zip_code,omitempty"`
}

func main() {
    company := Company{
        ID:   1001,
        Name: "科技有限公司",
        Employees: []User{
            {
                ID:       1,
                Name:     "张三",
                Email:    "zhangsan@company.com",
                IsActive: true,
                Address: &Address{
                    Street:  "中关村大街1号",
                    City:    "北京",
                    Country: "中国",
                    ZipCode: "100000",
                },
                Tags: []string{"后端开发", "Go专家"},
            },
            {
                ID:       2,
                Name:     "李四",
                Email:    "lisi@company.com",
                IsActive: true,
                Tags:     []string{"前端开发", "React专家"},
            },
        },
        Founded:  time.Date(2020, 1, 1, 0, 0, 0, 0, time.UTC),
        IsPublic: false,
        Revenue:  5000000.50,
        Departments: []string{"工程部", "市场部", "人事部"},
        Metadata: map[string]interface{}{
            "industry": "软件开发",
            "size":     "中型",
            "locations": []string{"北京", "上海", "深圳"},
        },
    }
    
    // 序列化复杂结构
    companyJSON, err := fxjson.MarshalIndent(company, "", "  ")
    if err != nil {
        panic(err)
    }
    
    fmt.Println("公司信息JSON:")
    fmt.Println(string(companyJSON))
}
```

### 5. 批量序列化

```go
// 批量序列化多个对象
users := []User{
    {ID: 1, Name: "张三", Email: "zhang@example.com"},
    {ID: 2, Name: "李四", Email: "li@example.com"},
    {ID: 3, Name: "王五", Email: "wang@example.com"},
}

// 方法1：直接序列化切片
usersJSON, err := fxjson.Marshal(users)
if err != nil {
    panic(err)
}

// 方法2：批量序列化为多个JSON字节数组
jsonArrays, err := fxjson.BatchMarshalStructs([]interface{}{
    users[0], users[1], users[2],
})
if err != nil {
    panic(err)
}

for i, jsonBytes := range jsonArrays {
    fmt.Printf("用户 %d: %s\n", i+1, string(jsonBytes))
}

// 方法3：并发批量序列化（适合大量数据）
workerCount := 4 // 使用4个工作协程
concurrentJSON, err := fxjson.BatchMarshalStructsConcurrent(
    []interface{}{users[0], users[1], users[2]}, 
    workerCount,
)
```

### 6. 流式序列化

```go
import (
    "bytes"
    "github.com/icloudza/fxjson"
)

// 流式序列化大数据
func streamMarshalExample() {
    var buffer bytes.Buffer
    
    // 创建流式序列化器
    marshaler := fxjson.NewStreamMarshaler(
        func(data []byte) error {
            _, err := buffer.Write(data)
            return err
        },
        fxjson.PrettySerializeOptions,
    )
    
    // 开始写入数组
    marshaler.StartArray()
    
    // 逐个写入用户
    users := []User{
        {ID: 1, Name: "张三", Email: "zhang@example.com"},
        {ID: 2, Name: "李四", Email: "li@example.com"},
        {ID: 3, Name: "王五", Email: "wang@example.com"},
    }
    
    for _, user := range users {
        err := marshaler.WriteValue(user)
        if err != nil {
            panic(err)
        }
    }
    
    // 结束数组
    marshaler.EndArray()
    marshaler.Close()
    
    fmt.Println("流式序列化结果:")
    fmt.Println(buffer.String())
}

// 流式序列化对象
func streamObjectExample() {
    var buffer bytes.Buffer
    
    marshaler := fxjson.NewStreamMarshaler(
        func(data []byte) error {
            _, err := buffer.Write(data)
            return err
        },
        fxjson.DefaultSerializeOptions,
    )
    
    // 开始写入对象
    marshaler.StartObject()
    
    // 逐个写入字段
    marshaler.WriteField("company", "科技公司")
    marshaler.WriteField("employees", users)
    marshaler.WriteField("founded", time.Now())
    
    // 结束对象
    marshaler.EndObject()
    marshaler.Close()
    
    fmt.Println("流式对象结果:")
    fmt.Println(buffer.String())
}
```

### 7. 特殊类型序列化

```go
import "time"

// 时间序列化
now := time.Now()

// 标准时间格式
timeJSON := fxjson.MarshalTime(now)
fmt.Println("时间JSON:", string(timeJSON))

// Unix时间戳
unixJSON := fxjson.MarshalTimeUnix(now)
fmt.Println("Unix时间戳:", string(unixJSON))

// 持续时间
duration := 5 * time.Minute
durationJSON := fxjson.MarshalDuration(duration)
fmt.Println("持续时间:", string(durationJSON))

// 二进制数据（Base64编码）
binaryData := []byte("Hello, 世界!")
binaryJSON := fxjson.MarshalBinary(binaryData)
fmt.Println("二进制数据:", string(binaryJSON))
```

### 8. 序列化性能优化

```go
// 性能对比示例
type BenchmarkData struct {
    ID    int64  `json:"id"`
    Name  string `json:"name"`
    Value string `json:"value"`
}

func performanceComparison() {
    data := BenchmarkData{
        ID:    12345,
        Name:  "测试数据",
        Value: "这是一个测试值",
    }
    
    // 标准序列化
    start := time.Now()
    for i := 0; i < 10000; i++ {
        _, _ = fxjson.Marshal(data)
    }
    standardTime := time.Since(start)
    
    // 快速序列化
    start = time.Now()
    for i := 0; i < 10000; i++ {
        _ = fxjson.FastMarshal(data)
    }
    fastTime := time.Since(start)
    
    // 结构体专用序列化
    start = time.Now()
    for i := 0; i < 10000; i++ {
        _ = fxjson.MarshalStructFast(data)
    }
    structTime := time.Since(start)
    
    fmt.Printf("标准序列化: %v\n", standardTime)
    fmt.Printf("快速序列化: %v (快 %.1fx)\n", fastTime, 
               float64(standardTime)/float64(fastTime))
    fmt.Printf("结构体序列化: %v (快 %.1fx)\n", structTime,
               float64(standardTime)/float64(structTime))
}
```

### 9. 序列化选项详解

```go
// 完整的序列化选项示例
func serializationOptions() {
    type Product struct {
        ID          int     `json:"id"`
        Name        string  `json:"name"`
        Price       float64 `json:"price"`
        Description string  `json:"description,omitempty"`
        HTML        string  `json:"html_content"`
        Weight      float64 `json:"weight"`
        Available   bool    `json:"available"`
    }
    
    product := Product{
        ID:          1,
        Name:        "智能手机",
        Price:       2999.99,
        Description: "", // 空值
        HTML:        "<p>这是<strong>产品</strong>描述</p>",
        Weight:      0.185,
        Available:   true,
    }
    
    // 1. 压缩模式（默认）
    compact, _ := fxjson.MarshalWithOptions(product, fxjson.SerializeOptions{
        Indent:     "",    // 无缩进
        EscapeHTML: false, // 不转义HTML
        SortKeys:   false, // 不排序键
        OmitEmpty:  false, // 不忽略空值
    })
    fmt.Println("压缩模式:", string(compact))
    
    // 2. 美化模式
    pretty, _ := fxjson.MarshalWithOptions(product, fxjson.SerializeOptions{
        Indent:     "  ",  // 2空格缩进
        EscapeHTML: false, // 不转义HTML
        SortKeys:   true,  // 按键排序
        OmitEmpty:  true,  // 忽略空值
    })
    fmt.Println("美化模式:\n", string(pretty))
    
    // 3. 安全模式（适合Web输出）
    safe, _ := fxjson.MarshalWithOptions(product, fxjson.SerializeOptions{
        Indent:          "  ",
        EscapeHTML:      true,  // 转义HTML字符
        SortKeys:        true,
        OmitEmpty:       true,
        FloatPrecision:  2,     // 浮点数保留2位小数
        UseNumberString: false,
    })
    fmt.Println("安全模式:\n", string(safe))
    
    // 4. 精确数值模式
    precise, _ := fxjson.MarshalWithOptions(product, fxjson.SerializeOptions{
        FloatPrecision:  4,    // 浮点数4位小数
        UseNumberString: true, // 大数字用字符串表示
    })
    fmt.Println("精确模式:", string(precise))
}
```

### 10. 错误处理和调试

```go
// 序列化错误处理
func marshalWithErrorHandling() {
    type ProblematicStruct struct {
        Channel chan int `json:"channel"` // 不能序列化的类型
        Func    func()   `json:"func"`    // 不能序列化的类型
        Valid   string   `json:"valid"`
    }
    
    data := ProblematicStruct{
        Channel: make(chan int),
        Func:    func() {},
        Valid:   "这个字段可以序列化",
    }
    
    // 尝试序列化
    result, err := fxjson.Marshal(data)
    if err != nil {
        fmt.Printf("序列化错误: %v\n", err)
        
        // 使用FastMarshal作为后备（忽略错误）
        safeResult := fxjson.FastMarshal(struct {
            Valid string `json:"valid"`
        }{
            Valid: data.Valid,
        })
        fmt.Printf("安全序列化结果: %s\n", string(safeResult))
    } else {
        fmt.Printf("序列化成功: %s\n", string(result))
    }
}

// 调试序列化过程
func debugMarshaling() {
    user := User{
        ID:   123,
        Name: "调试用户",
    }
    
    // 启用调试模式
    fxjson.EnableDebugMode()
    defer fxjson.DisableDebugMode()
    
    // 序列化并观察调试信息
    result, err := fxjson.Marshal(user)
    if err != nil {
        panic(err)
    }
    
    fmt.Printf("调试序列化结果: %s\n", string(result))
}
```

## 最佳实践

### 1. 始终使用默认值

```go
// ❌ 不要这样做
value, err := node.Get("key").String()
if err != nil {
    // 处理错误
}

// ✅ 这样做
value := node.Get("key").StringOr("默认值")
```

### 2. 深层嵌套使用路径访问

```go
// ❌ 冗长且容易出错
city := node.Get("user").Get("address").Get("city").StringOr("")

// ✅ 清晰可读
city := node.GetPath("user.address.city").StringOr("")
```

### 3. 转换前进行类型检查

```go
// ✅ 安全的方法
field := node.Get("unknown_field")
if field.IsNumber() {
    value := field.IntOr(0)
    // 使用值
} else if field.IsString() {
    value := field.StringOr("")
    // 使用值
}
```

### 4. 处理前进行验证

```go
// ✅ 始终验证结构
requiredFields := []string{"id", "name", "email"}
if !node.HasAllPaths(requiredFields...) {
    return errors.New("缺少必需字段")
}

// 然后安全处理
id := node.Get("id").IntOr(0)
name := node.Get("name").StringOr("")
email := node.Get("email").StringOr("")
```

### 5. 使用 ForEach 提高性能

```go
// ❌ 对大对象/数组很慢
for i := 0; i < array.Len(); i++ {
    item := array.Index(i)
    // 处理
}

// ✅ 快速，零分配
array.ArrayForEach(func(i int, item fxjson.Node) bool {
    // 处理
    return true
})
```

### 6. 序列化最佳实践

```go
// ✅ 选择合适的序列化方法
// 普通场景 - 使用 Marshal
data, err := fxjson.Marshal(obj)

// 性能敏感场景 - 使用 FastMarshal  
data := fxjson.FastMarshal(obj)

// 大量数据 - 使用批量或流式序列化
results, err := fxjson.BatchMarshalStructs(objects)

// ✅ 使用合适的选项
opts := fxjson.SerializeOptions{
    Indent:     "  ",   // 开发时美化
    OmitEmpty:  true,   // 减少输出大小
    SortKeys:   true,   // 确保一致性
    EscapeHTML: true,   // Web安全
}

// ✅ 缓存频繁使用的结构
type CachedStruct struct {
    cachedJSON []byte
    dirty      bool
}

func (c *CachedStruct) MarshalJSON() ([]byte, error) {
    if c.dirty || c.cachedJSON == nil {
        var err error
        c.cachedJSON, err = fxjson.Marshal(c)
        if err != nil {
            return nil, err
        }
        c.dirty = false
    }
    return c.cachedJSON, nil
}
```