# API 文档

本项目的 API 文档采用 **OpenAPI Specification v3.1.1** 规范。

## 文档位置

- **OpenAPI 规范文件**: [`docs/openapi.json`](./openapi.json)

## 查看方式

### 1. 直接查看 JSON 文件
打开 `docs/openapi.json` 查看原始规范。

### 2. 使用 Swagger Editor
访问 [Swagger Editor](https://editor.swagger.io/)，粘贴 `docs/openapi.json` 内容。

### 3. 使用本地工具
```bash
# 使用 swagger-cli 验证
npx swagger-cli validate docs/openapi.json

# 使用 swagger-ui 本地预览
npx -y @redocly/cli preview-docs docs/openapi.json
```

## 添加新 API

`backend-dev` Agent 在开发新 API 后，需更新 `docs/openapi.json`：

1. 在 `paths` 下添加新端点
2. 定义请求方法、参数、请求体 schema
3. 定义所有可能的响应及 schema
4. 在 `components.schemas` 中定义可复用的数据结构

## OpenAPI v3.1.1 示例

```json
{
  "openapi": "3.1.1",
  "info": {
    "title": "API 名称",
    "version": "1.0.0"
  },
  "paths": {
    "/api/users": {
      "post": {
        "summary": "创建用户",
        "requestBody": {
          "content": {
            "application/json": {
              "schema": {
                "type": "object",
                "properties": {
                  "name": {"type": "string"},
                  "email": {"type": "string", "format": "email"}
                },
                "required": ["name", "email"]
              }
            }
          }
        },
        "responses": {
          "201": {
            "description": "用户创建成功",
            "content": {
              "application/json": {
                "schema": {
                  "$ref": "#/components/schemas/User"
                }
              }
            }
          }
        }
      }
    }
  },
  "components": {
    "schemas": {
      "User": {
        "type": "object",
        "properties": {
          "id": {"type": "string"},
          "name": {"type": "string"},
          "email": {"type": "string", "format": "email"}
        },
        "required": ["id", "name", "email"]
      }
    }
  }
}
```

## 参考资源

- [OpenAPI Specification v3.1.1](https://spec.openapis.org/oas/v3.1.1)
- [OpenAPI Initiative](https://github.com/OAI/OpenAPI-Specification)
- [Swagger Editor](https://editor.swagger.io/)

---

*最后更新：2026-03-18*
