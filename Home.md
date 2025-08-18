# FxJSON Wiki 🚀

  欢迎来到 FxJSON 的官方文档 Wiki！

  ## 关于 FxJSON

  FxJSON 是一个专注于高性能的 Go JSON 解析库，提供高效的 JSON 遍历和访问能力。相比标准库，它在保持内存安全和易用性的同时，显著提升了性能表现。

  ## ✨ 核心特性

  - 🔥 **高性能** - 优化的遍历操作，性能提升显著
  - ⚡ **内存高效** - 核心操作最小化内存分配
  - 🛡️ **内存安全** - 完善的边界检查和安全机制
  - 🎯 **易于使用** - 链式调用，直观的 API 设计
  - 🔧 **功能完整** - 支持所有 JSON 数据类型和复杂嵌套结构

  ## 文档导航

  ### 基础使用
  - [FxJSON 使用指南 (中文)](https://github.com/icloudza/fxjson/wiki/FxJSON-%E4%BD%BF%E7%94%A8%E6%8C%87%E5%8D%97%EF%BC%88%E4%B8%AD%E6%96%87%EF%BC%89)
  - [FxJSON use guidelines (English)](https://github.com/icloudza/fxjson/wiki/FxJSON-use-guidelines-(English))

  ### 快速开始

  ```go
  go get github.com/icloudza/fxjson

  package main

  import (
      "fmt"
      "github.com/icloudza/fxjson"
  )

  func main() {
      jsonData := []byte(`{"name": "Alice", "age": 30}`)
      node := fxjson.FromBytes(jsonData)

      name, _ := node.Get("name").String()
      age, _ := node.Get("age").Int()

      fmt.Printf("Name: %s, Age: %d\n", name, age)
  }
  ```

  🤝 贡献

  欢迎提交 Issues 和 Pull Requests 来帮助改进 FxJSON！

  📄 许可证

  [MIT License](https://github.com/icloudza/fxjson/blob/main/LICENSE)