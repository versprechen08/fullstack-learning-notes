# 文件上传全栈深度解析

> 基于 Single File Upload Flow ticket 的实战经验整理。涵盖 S3 预签名上传、NestJS 后端实现、React 前端拖拽上传 UI、全栈测试。

---

## 目录

1. [S3 与预签名 URL](#1-s3-与预签名-url)
2. [TypeScript 工具类型 — Record](#2-typescript-工具类型--record)
3. [MIME 类型与文件扩展名](#3-mime-类型与文件扩展名)
4. [Zod 进阶 — refine、nativeEnum、safeParse](#4-zod-进阶--refinenativeenumsafeparse)
5. [Shared Package — Barrel 导出模式](#5-shared-package--barrel-导出模式)
6. [NestJS 依赖注入 — Symbol 注入与 @Inject](#6-nestjs-依赖注入--symbol-注入与-inject)
7. [TypeORM createQueryBuilder — 原子数据库更新](#7-typeorm-createquerybuilder--原子数据库更新)
8. [NestJS Controller — Guards、Roles、Decorators](#8-nestjs-controller--guardsrolesdecorators)
9. [NestJS Module 注册机制](#9-nestjs-module-注册机制)
10. [TanStack Query — useMutation 与 mutateAsync](#10-tanstack-query--usemutation-与-mutatasync)
11. [XMLHttpRequest vs fetch — 上传进度追踪](#11-xmlhttprequest-vs-fetch--上传进度追踪)
12. [React 拖拽上传 UI — Drag and Drop](#12-react-拖拽上传-ui--drag-and-drop)
13. [前端角色控制 — 条件渲染](#13-前端角色控制--条件渲染)
14. [测试技巧 — overrideGuard 与 vi.hoisted](#14-测试技巧--overrideguard-与-vihoisted)

---

## 1. S3 与预签名 URL

### 什么是 S3？

S3（Simple Storage Service）是 Amazon 的云存储服务。可以理解为一个**无限大的网盘**，专门用来存文件。

```
传统做法：文件存在你的服务器硬盘上
  → 硬盘满了怎么办？服务器挂了文件丢了怎么办？

S3 做法：文件存在 Amazon 的基础设施上
  → 自动备份、无限容量、按用量付费
```

我们项目本地开发用的是 **MinIO** — 一个开源的 S3 兼容存储。Docker Compose 跑 MinIO，上线后切换到 AWS S3。因为 API 完全一样，代码不需要改。

**S3 的核心概念：**

| 概念 | 类比 | 说明 |
|------|------|------|
| Bucket（桶） | 硬盘分区 | 顶级容器，比如 `landiq-documents` |
| Object（对象） | 文件 | 桶里的每个文件 |
| Key | 文件路径 | 文件在桶里的唯一路径，如 `org-uuid/abc123.pdf` |

### 什么是预签名 URL（Presigned URL）？

**核心问题：** 用户要上传一个 50MB 的 PDF，怎么传到 S3？

**方案 A — 不用预签名（慢，费钱）：**

```
浏览器 ──── 50MB 文件 ────→ 你的 NestJS 服务器 ──── 50MB 文件 ────→ S3
```

文件要经过你的服务器中转。服务器带宽被占满、内存要 buffer 整个文件、上传速度慢、服务器成本高。

**方案 B — 用预签名（快，省钱）：**

```
1. 浏览器  ──── "我要传 report.pdf" ────→ NestJS 服务器
2. NestJS   ──── "给我一个上传 URL" ────→ S3
3. S3       ──── "用这个 URL，10分钟内有效" ──→ NestJS
4. NestJS   ──── "拿去，直接传到这个 URL" ──→ 浏览器
5. 浏览器   ──── 50MB 文件 ────────────────→ S3（直传！不经过服务器）
6. 浏览器   ──── "传完了，帮我记录一下" ────→ NestJS
```

**预签名 URL** 是 S3 生成的一个临时 URL，包含加密签名。拿到这个 URL 的人可以在有效期内直接上传/下载文件，**不需要 S3 密钥**。

```
普通 S3 URL:
https://s3.amazonaws.com/landiq-docs/org123/abc.pdf

预签名 URL（多了签名参数）:
https://s3.amazonaws.com/landiq-docs/org123/abc.pdf
  ?X-Amz-Algorithm=AWS4-HMAC-SHA256
  &X-Amz-Signature=a1b2c3d4e5...    ← 加密签名，证明被授权了
  &X-Amz-Expires=3600               ← 3600秒后过期
```

### fileKey 是什么？

fileKey 是文件在 S3 桶里的**唯一路径**（S3 里叫 "key"）：

```
你电脑上:    /Users/zq08/Documents/report.pdf
S3 里:       org-uuid-123/a7b3c9d2.pdf
             ^^^^^^^^^^^^  ^^^^^^^^^^
             组织 ID 前缀   随机文件名
```

**为什么不用原始文件名？**
- 用户可能上传同名文件
- 文件名可能有中文、特殊字符
- 随机名防止猜测（安全）

**为什么以 organisationId 开头？**
- 数据隔离 — 每个组织的文件在 S3 有自己的 "文件夹"
- 安全校验 — 后端检查 `fileKey.startsWith(organisationId + '/')` 防止声称传了别的组织的文件

**fileKey 是连接 S3 和数据库的纽带：**

```
S3 里:  桶 landiq-docs → key "org123/abc.pdf" → 实际文件内容（二进制）
数据库: documents 表 → file_key = "org123/abc.pdf" → 元数据（名称、大小、谁传的...）
```

### "注册文档" 是什么意思？

文件上传到 S3 后，S3 只存了文件内容。但是 "这个文件叫什么？谁传的？属于哪个项目？" 这些信息 S3 不管，需要存到 PostgreSQL 的 `documents` 表。**把元数据写入数据库就叫 "注册"。**

```
上传流程的 3 步：

1. Presign（预签名）→ "我要传文件"        → 后端说 "用这个 URL 传"
2. Upload（上传）   → 浏览器直传文件到 S3  → S3 存好了文件内容
3. Register（注册） → "文件传好了，记录吧" → 后端把元数据写入 documents 表
```

对应 3 个 API 请求：

```
POST /documents/upload/presign  → 返回 { url, fileKey, expiresIn }
PUT  <presigned-url>            → 直传文件到 S3（不经过我们服务器）
POST /documents                 → 传 { name, fileKey, fileSize, ... }，写入数据库
```

### 实际代码中的完整流程

**前端 `useUploadFile` hook 把 3 步串起来：**

```ts
// apps/portal/src/hooks/use-document-upload.ts

async (file: File) => {
    // Step 1: 向后端请求预签名 URL
    const { url, fileKey } = await presign.mutateAsync({
        fileName: file.name,      // "report.pdf"
        mimeType: file.type,      // "application/pdf"
        fileSize: file.size,      // 1048576 (bytes)
    })

    // Step 2: 用预签名 URL 直传文件到 S3
    const xhr = new XMLHttpRequest()
    xhr.open('PUT', url)                    // url = 预签名 URL
    xhr.setRequestHeader('Content-Type', file.type)
    xhr.send(file)                          // 文件直接到 S3

    // Step 3: 告诉后端 "文件已上传，请记录"
    await createDocument.mutateAsync({
        name: file.name,
        fileKey,                            // "org123/abc456.pdf"
        fileSize: file.size,
        mimeType: file.type,
        fileExtension: '.pdf',
    })
}
```

**后端 presign() 做了什么：**

```ts
// apps/api/src/documents/documents.service.ts

async presign(organisationId: string, dto: PresignRequest) {
    // 验证：文件类型允许吗？大小超限吗？配额够吗？
    // 然后调用存储服务生成预签名 URL
    const result = await this.storageService.generatePresignedUploadUrl({
        organisationId,
        extension: '.pdf',
        mimeType: 'application/pdf',
    })
    return { url: result.url, fileKey: result.fileKey, expiresIn: result.expiresIn }
}
```

**后端 createDocument() 做了什么：**

```ts
async createDocument(organisationId: string, userId: string, dto: CreateDocumentInput) {
    // 1. 安全检查：fileKey 属于这个组织吗？
    // 2. 原子递增存储用量（下面第 7 节详解）
    // 3. 往 documents 表插入一行记录
    const document = this.documentRepo.create({ name: dto.name, fileKey: dto.fileKey, ... })
    return this.documentRepo.save(document)
}
```

---

## 2. TypeScript 工具类型 — Record

`Record<K, V>` 是 TypeScript 的内置工具类型，表示**一个对象，key 的类型是 K，value 的类型是 V**。

```ts
// 这两种写法完全等价：
const a: Record<string, string> = { 'application/pdf': 'PDF' }
const b: { [key: string]: string } = { 'application/pdf': 'PDF' }

// Record 更简洁，是推荐写法
```

**常见用法：**

```ts
Record<string, string>      // { [key: string]: string }     — 字符串字典
Record<string, number>      // { [key: string]: number }     — 字符串→数字映射
Record<string, string[]>    // { [key: string]: string[] }   — 字符串→数组映射
Record<string, unknown>     // { [key: string]: unknown }    — 任意值的字典
```

**本项目中的实际例子：**

```ts
// key = MIME 类型, value = 人类可读标签
const ALLOWED_MIME_TYPES: Record<string, string> = {
    'application/pdf': 'PDF',
    'image/png': 'PNG',
}

// key = MIME 类型, value = 扩展名数组
const MIME_TO_EXTENSIONS: Record<string, string[]> = {
    'application/pdf': ['.pdf'],
    'image/jpeg': ['.jpg', '.jpeg'],
}

// TypeORM entity 里的 jsonb 列
metadata: Record<string, unknown>   // 任意 JSON 结构
```

### 相关工具类型对比

| 工具类型 | 含义 | 例子 |
|----------|------|------|
| `Record<K, V>` | key 类型为 K，value 类型为 V 的对象 | `Record<string, number>` |
| `Partial<T>` | T 的所有属性变为可选 | `Partial<User>` → `{ name?: string, email?: string }` |
| `Pick<T, K>` | 从 T 中只取指定属性 | `Pick<User, 'name'>` → `{ name: string }` |
| `Omit<T, K>` | 从 T 中排除指定属性 | `Omit<User, 'password'>` |

---

## 3. MIME 类型与文件扩展名

### 什么是 MIME 类型？

MIME（Multipurpose Internet Mail Extensions）是互联网标准的文件格式标识。每个文件在网络传输时都带一个 MIME 类型，告诉接收方 "这是什么格式"。

```
格式：类型/子类型

text/html           → HTML 网页
text/csv            → CSV 表格
image/png           → PNG 图片
image/jpeg          → JPEG 图片
application/pdf     → PDF 文档
application/json    → JSON 数据
application/vnd.openxmlformats-officedocument.wordprocessingml.document → DOCX
```

### MIME 与扩展名的关系

| 用户看到的 | 扩展名 | MIME 类型 | 说明 |
|-----------|--------|-----------|------|
| 报告.pdf | `.pdf` | `application/pdf` | 一对一 |
| 照片.jpg | `.jpg` | `image/jpeg` | 一个 MIME 两个扩展名 |
| 照片.jpeg | `.jpeg` | `image/jpeg` | 同上 |
| 合同.docx | `.docx` | `application/vnd.openxmlformats-...` | MIME 很长 |

### 在代码中怎么用？

**浏览器给你 MIME 类型：**

```ts
// 用户选了一个文件
const file: File = event.target.files[0]
file.name  // "report.pdf"        — 文件名
file.type  // "application/pdf"   — MIME 类型（浏览器自动识别）
file.size  // 1048576             — 文件大小（字节）
```

**HTML input 用 MIME 限制可选文件：**

```html
<!-- accept 属性限制文件选择器只显示允许的类型 -->
<input type="file" accept="application/pdf,image/png,image/jpeg" />
```

**我们生成 accept 字符串的方式：**

```ts
// 把 ALLOWED_MIME_TYPES 的所有 key 用逗号连接
export const ACCEPT_STRING = Object.keys(ALLOWED_MIME_TYPES).join(',')
// 结果: "application/pdf,image/png,image/jpeg,image/webp,..."
```

**`in` 运算符检查 key 是否存在：**

```ts
export function isAllowedMimeType(mime: string): boolean {
    return mime in ALLOWED_MIME_TYPES
    // 'application/pdf' in { 'application/pdf': 'PDF', ... }  → true
    // 'application/exe' in { 'application/pdf': 'PDF', ... }  → false
}
```

---

## 4. Zod 进阶 — refine、nativeEnum、safeParse

### .refine() — 自定义验证

当 Zod 内置的 `.min()` `.max()` 不够用时，`.refine()` 让你写任意验证逻辑：

```ts
mimeType: z
    .string()
    .min(1)
    .refine((v) => v in ALLOWED_MIME_TYPES, {
        message: 'File type is not allowed',
    }),
```

`.refine()` 接收两个参数：
1. 验证函数 — 返回 `true` 通过，`false` 失败
2. 错误信息对象

```ts
// 更多 refine 例子
z.string().refine((v) => v.startsWith('https://'), {
    message: 'Must be an HTTPS URL',
})

z.number().refine((v) => v % 2 === 0, {
    message: 'Must be an even number',
})
```

### z.nativeEnum() — 验证 TypeScript enum

```ts
// TypeScript enum
enum DocType {
    Dcp = 'dcp',
    Feasibility = 'feasibility',
    General = 'general',
    // ...
}

// Zod 直接验证 enum 值
docType: z.nativeEnum(DocType).optional()
// 有效: 'dcp', 'feasibility', 'general'
// 无效: 'random', 123, null
```

对比 `z.enum()`：

```ts
z.enum(['dcp', 'feasibility', 'general'])  // 手写字符串列表 — 和 enum 重复
z.nativeEnum(DocType)                       // 直接用 TypeScript enum — 不重复
```

### safeParse vs parse

```ts
// parse — 失败直接抛异常
try {
    const data = schema.parse(input)  // 成功返回数据
} catch (err) {
    // ZodError
}

// safeParse — 不抛异常，返回结果对象
const result = schema.safeParse(input)
if (result.success) {
    console.log(result.data)   // 验证后的数据
} else {
    console.log(result.error)  // ZodError 对象
}
```

**在 Controller 中的用法：**

```ts
const result = presignRequestSchema.safeParse(body)
if (!result.success) {
    // .flatten().fieldErrors 把错误转成扁平格式
    // { fileName: ['Required'], mimeType: ['File type is not allowed'] }
    throw new BadRequestException(result.error.flatten().fieldErrors)
}
// result.data 是验证通过的数据，类型安全
return this.service.presign(orgId, result.data)
```

**为什么 controller 用 safeParse 而不是 parse？**
因为 `parse` 抛的是 ZodError，NestJS 会把它当 500 内部错误。我们想要 400 BadRequest，所以用 `safeParse` 手动控制错误响应。

### z.infer — 从 schema 推导类型

```ts
const presignRequestSchema = z.object({
    fileName: z.string(),
    mimeType: z.string(),
    fileSize: z.number(),
})

// 自动推导出 TypeScript 类型，不需要手写 interface
type PresignRequest = z.infer<typeof presignRequestSchema>
// 等同于:
// interface PresignRequest {
//     fileName: string
//     mimeType: string
//     fileSize: number
// }
```

---

## 5. Shared Package — Barrel 导出模式

### 什么是 Barrel File？

Barrel（桶）文件是一个 `index.ts`，集中导出模块的所有公开 API。

```ts
// packages/shared/src/index.ts — 这就是 barrel file

export { ALLOWED_MIME_TYPES, isAllowedMimeType } from './constants/file-types.js'
export { presignRequestSchema, type PresignRequest } from './schemas/document.schema.js'
```

**好处：** 外部使用者只需要一个 import 路径：

```ts
// 不需要知道内部文件结构
import { ALLOWED_MIME_TYPES, presignRequestSchema, type PresignRequest } from '@landiq/shared'

// 而不是：
import { ALLOWED_MIME_TYPES } from '@landiq/shared/src/constants/file-types'
import { presignRequestSchema } from '@landiq/shared/src/schemas/document.schema'
```

### 为什么 import 路径用 `.js` 结尾？

```ts
export { ... } from './constants/file-types.js'   // ← 注意 .js
```

因为 shared 包编译成 ESM（ES Modules）格式，Node.js 的 ESM 模式要求 import 路径必须带扩展名。虽然源码是 `.ts`，但编译后变成 `.js`，所以 import 路径写 `.js`。

---

## 6. NestJS 依赖注入 — Symbol 注入与 @Inject

### 基础回顾：@InjectRepository

```ts
constructor(
    @InjectRepository(Document)
    private readonly documentRepo: Repository<Document>,
)
```

这是 TypeORM 的标准注入模式：
1. `DocumentsModule` 里 `imports: [TypeOrmModule.forFeature([Document])]` 注册了 Document entity
2. `@InjectRepository(Document)` 告诉 NestJS "请给我操作 Document 表的 Repository"
3. `Repository<Document>` 是 TypeORM 提供的通用数据库操作类（有 find、save、create、delete 等方法）

### Symbol 注入：@Inject(STORAGE_SERVICE)

```ts
// storage.service.ts — 定义接口 + Symbol
export interface StorageService {
    generatePresignedUploadUrl(params: PresignedUploadParams): Promise<PresignedUploadResult>
    generatePresignedDownloadUrl(fileKey: string): Promise<PresignedDownloadResult>
    deleteObject(fileKey: string): Promise<void>
}
export const STORAGE_SERVICE = Symbol('STORAGE_SERVICE')
```

```ts
// documents.service.ts — 使用
constructor(
    @Inject(STORAGE_SERVICE)
    private readonly storageService: StorageService,
)
```

**为什么用 Symbol 而不是类名？**

因为 `StorageService` 是一个 **interface**（接口），不是 class。TypeScript 编译后 interface 会被擦除（不存在于运行时），NestJS 的 DI 系统找不到它。

Symbol 是 JavaScript 的原始类型，保证全局唯一：

```ts
const STORAGE_SERVICE = Symbol('STORAGE_SERVICE')
// Symbol 只等于自己
STORAGE_SERVICE === STORAGE_SERVICE  // true
Symbol('STORAGE_SERVICE') === Symbol('STORAGE_SERVICE')  // false — 每次都创建新的
```

**StorageModule（`@Global()` 全局模块）负责绑定接口到实现：**

```ts
// storage.module.ts（已有代码，简化版）
@Global()  // 全局模块 — 所有其他模块都能用，不需要 import
@Module({
    providers: [{
        provide: STORAGE_SERVICE,        // 注入 token
        useClass: MinioStorageService,   // 实际实现类
    }],
    exports: [STORAGE_SERVICE],
})
export class StorageModule {}
```

所以当 `DocumentsService` 请求 `@Inject(STORAGE_SERVICE)` 时，NestJS 知道要给一个 `MinioStorageService` 实例。上线后只需要把 `useClass` 改成 `S3StorageService`，其他代码不需要改 — 这就是依赖倒置原则（Dependency Inversion）。

---

## 7. TypeORM createQueryBuilder — 原子数据库更新

### 问题：存储配额检查的竞态条件

用户上传文件时需要递增组织的 `storage_used_bytes`。天真做法：

```ts
// ❌ 有竞态条件（race condition）
const org = await orgRepo.findOneBy({ id: organisationId })
if (org.storageUsedBytes + fileSize > org.storageLimitBytes) {
    throw new Error('Quota exceeded')
}
org.storageUsedBytes += fileSize
await orgRepo.save(org)
```

**问题：** 如果两个用户同时上传，都读到 `storageUsedBytes = 90MB`，都检查通过（90 + 8 < 100），然后都写入。最终 `storageUsedBytes` 变成 98MB 而不是 106MB — 配额被突破了。

### 解决方案：原子 SQL 更新

```ts
// ✅ 原子操作 — 检查和更新在同一条 SQL 里完成
const updateResult = await this.orgRepo
    .createQueryBuilder()
    .update(Organisation)
    .set({
        storageUsedBytes: () => `storage_used_bytes + ${dto.fileSize}`,
    })
    .where('id = :id', { id: organisationId })
    .andWhere('storage_used_bytes + :size <= storage_limit_bytes', {
        size: dto.fileSize,
    })
    .execute()

if (updateResult.affected === 0) {
    throw new UnprocessableEntityException('Storage quota exceeded')
}
```

**翻译成 SQL：**

```sql
UPDATE organisations
SET storage_used_bytes = storage_used_bytes + 1048576
WHERE id = 'org-uuid'
  AND storage_used_bytes + 1048576 <= storage_limit_bytes;
```

**为什么是原子的？**
- 数据库在执行这条 UPDATE 时会对行加锁
- `WHERE` 条件在加锁后的当前值上判断
- 两个并发请求排队执行，第一个成功后第二个看到的是更新后的值
- `affected === 0` 表示 WHERE 条件不满足（配额不够），没有行被更新

### createQueryBuilder 详解

```ts
this.orgRepo
    .createQueryBuilder()       // 创建查询构建器
    .update(Organisation)       // UPDATE organisations
    .set({                      // SET ...
        // 箭头函数 → "直接用 SQL 表达式，不是普通值"
        storageUsedBytes: () => `storage_used_bytes + ${dto.fileSize}`,
        // 如果写成: storageUsedBytes: 100
        // 生成: SET storage_used_bytes = 100
        // 写成箭头函数:
        // 生成: SET storage_used_bytes = storage_used_bytes + 1048576
    })
    .where('id = :id', { id: organisationId })     // WHERE id = $1
    .andWhere('storage_used_bytes + :size <= storage_limit_bytes', {
        size: dto.fileSize,                         // AND storage_used_bytes + $2 <= storage_limit_bytes
    })
    .execute()                  // 执行，返回 { affected: number, raw: ... }
```

**`:id` 和 `:size` 是参数占位符** — TypeORM 把它们转成 PostgreSQL 的 `$1`, `$2` 参数化查询，防止 SQL 注入。

---

## 8. NestJS Controller — Guards、Roles、Decorators

### 装饰器组合

```ts
@Controller('documents')                    // 路由前缀 → /api/v1/documents
@UseGuards(JwtAuthGuard, RolesGuard)        // 全局守卫 — 两个 guard 按顺序执行
export class DocumentsController {

    @Post('upload/presign')                 // POST /api/v1/documents/upload/presign
    @Roles(OrgRole.Member)                  // 最低角色要求
    async presign(
        @CurrentUser('organisationId') organisationId: string | null,  // 从 JWT 取字段
        @Body() body: PresignRequest,       // 请求体
    ) { ... }
}
```

### Guard 执行顺序

```
请求进来
  │
  ▼
JwtAuthGuard — 验证 JWT token 是否有效
  │ 无效 → 401 Unauthorized
  ▼
RolesGuard — 检查用户角色是否足够
  │ 不够 → 403 Forbidden
  ▼
Controller 方法执行
```

### @Roles() 和层级系统

```ts
// 角色层级（roles.guard.ts 里定义的）
const ROLE_HIERARCHY = {
    viewer: 10,
    member: 20,
    manager: 30,
    admin: 40,
    owner: 50,
}

// RolesGuard 的判断逻辑
const userLevel = ROLE_HIERARCHY[user.role]   // 用户实际角色的层级
const hasRole = requiredRoles.some(r => userLevel >= ROLE_HIERARCHY[r])
```

所以 `@Roles(OrgRole.Member)` 意味着：

| 用户角色 | 层级 | ≥ 20? | 结果 |
|---------|------|-------|------|
| viewer | 10 | ❌ | 被拦截（403） |
| member | 20 | ✅ | 通过 |
| manager | 30 | ✅ | 通过 |
| admin | 40 | ✅ | 通过 |
| owner | 50 | ✅ | 通过 |

### @CurrentUser() — 自定义参数装饰器

```ts
// JWT 验证后，request.user 包含用户信息
// @CurrentUser('organisationId') 从中提取特定字段

@CurrentUser('id') userId: string                        // request.user.id
@CurrentUser('organisationId') organisationId: string    // request.user.organisationId
@CurrentUser() user: CurrentUserPayload                  // 整个 user 对象
```

---

## 9. NestJS Module 注册机制

### Module 三件套

```ts
@Module({
    imports: [TypeOrmModule.forFeature([Document, Organisation])],  // 依赖
    controllers: [DocumentsController],                             // HTTP 入口
    providers: [DocumentsService],                                  // 业务逻辑
    exports: [DocumentsService],                                    // 对外暴露
})
export class DocumentsModule {}
```

| 属性 | 作用 | 类比 |
|------|------|------|
| `imports` | 导入其他模块的功能 | "我需要用到这些工具" |
| `controllers` | 注册 HTTP 路由处理器 | "这些是我的服务窗口" |
| `providers` | 注册可注入的服务 | "这些是我的内部员工" |
| `exports` | 导出给其他模块用 | "其他部门可以找我借这些人" |

### TypeOrmModule.forFeature()

```ts
imports: [TypeOrmModule.forFeature([Document, Organisation])]
```

这告诉 TypeORM："这个模块需要操作 Document 和 Organisation 表"。之后 `@InjectRepository(Document)` 才能工作。

### @Global() 模块

```ts
// StorageModule 不需要在 imports 里写 — 因为它是 @Global()
@Global()
@Module({ ... })
export class StorageModule {}
```

`@Global()` 模块注册一次就全局可用。所以 `DocumentsModule` 的 `imports` 里没有 `StorageModule`，但 `@Inject(STORAGE_SERVICE)` 仍然能工作。

### 在 AppModule 注册

新模块必须在 `AppModule` 的 `imports` 里注册才会生效：

```ts
// app.module.ts
@Module({
    imports: [
        // ... 其他模块
        DocumentsModule,   // ← 新增
    ],
})
export class AppModule {}
```

不注册 → NestJS 不知道这个模块存在 → Controller 不会处理请求。

---

## 10. TanStack Query — useMutation 与 mutateAsync

### useMutation 基础

```ts
export function usePresignUpload() {
    return useMutation({
        mutationFn: (data: PresignRequest) =>
            apiFetch<PresignResponse>('/documents/upload/presign', {
                method: 'POST',
                body: JSON.stringify(data),
            }),
    })
}
```

`useMutation` 返回的对象包含：

```ts
const presign = usePresignUpload()

presign.mutate(data)         // 回调风格 — 不返回 Promise
presign.mutateAsync(data)    // Promise 风格 — 返回 Promise，可以 await
presign.isPending            // 是否正在执行
presign.isError              // 是否失败
presign.error                // 错误对象
presign.data                 // 成功时的返回数据
```

### mutate vs mutateAsync

```ts
// mutate — 用回调处理结果
presign.mutate(data, {
    onSuccess: (result) => { console.log(result) },
    onError: (err) => { console.log(err) },
})

// mutateAsync — 返回 Promise，可以 await
const result = await presign.mutateAsync(data)
```

**什么时候用哪个？**

- **mutate** — 单个独立操作（点击按钮保存）
- **mutateAsync** — 需要串联多步操作（presign → upload → register），用 await 串起来

### invalidateQueries — 缓存失效

```ts
export function useCreateDocument() {
    const queryClient = useQueryClient()
    return useMutation({
        mutationFn: (data) => apiFetch('/documents', { ... }),
        onSuccess: () => {
            // 让所有以 ['documents'] 开头的查询缓存失效
            queryClient.invalidateQueries({ queryKey: ['documents'] })
        },
    })
}
```

**效果：** 文档上传成功后，如果页面上有 `useQuery({ queryKey: ['documents'] })` 获取文档列表，TanStack Query 会自动重新拉取最新数据。用户不需要手动刷新页面。

---

## 11. XMLHttpRequest vs fetch — 上传进度追踪

### 为什么不用 fetch？

```ts
// fetch 可以上传文件
await fetch(presignedUrl, {
    method: 'PUT',
    body: file,
    headers: { 'Content-Type': file.type },
})
// ✅ 能上传
// ❌ 但是没有进度回调 — 你不知道传了多少
```

`fetch` API 的设计中**没有上传进度事件**。它只能告诉你 "开始了" 和 "完成了"，不能告诉你 "传了 43%"。

### XMLHttpRequest 支持上传进度

```ts
const xhr = new XMLHttpRequest()

// xhr.upload 是上传通道，有 progress 事件
xhr.upload.addEventListener('progress', (e) => {
    if (e.lengthComputable) {
        const percent = Math.round((e.loaded / e.total) * 100)
        // e.loaded = 已上传字节数
        // e.total = 总字节数
        setProgress(percent)  // 更新 React state → UI 进度条更新
    }
})

xhr.addEventListener('load', () => {
    // 上传完成（不管成功失败）
    if (xhr.status >= 200 && xhr.status < 300) {
        resolve()  // 成功
    } else {
        reject(new Error(`Status ${xhr.status}`))
    }
})

xhr.addEventListener('error', () => {
    reject(new Error('Network error'))
})

xhr.open('PUT', presignedUrl)
xhr.setRequestHeader('Content-Type', file.type)
xhr.send(file)  // 开始上传
```

### 为什么包在 Promise 里？

`XMLHttpRequest` 是基于事件的旧 API，不返回 Promise。为了能用 `await`，我们手动包一层：

```ts
await new Promise<void>((resolve, reject) => {
    const xhr = new XMLHttpRequest()
    xhr.addEventListener('load', () => { resolve() })
    xhr.addEventListener('error', () => { reject(new Error('...')) })
    xhr.open('PUT', url)
    xhr.send(file)
})
// 这行代码会等到 resolve() 或 reject() 被调用
```

---

## 12. React 拖拽上传 UI — Drag and Drop

### 三个必须的事件

浏览器的拖拽 API 需要处理 3 个事件：

```tsx
function handleDragOver(e: React.DragEvent) {
    e.preventDefault()       // ← 必须！浏览器默认不允许 drop
    setIsDragOver(true)      // 高亮拖拽区域
}

function handleDragLeave(e: React.DragEvent) {
    e.preventDefault()
    setIsDragOver(false)     // 取消高亮
}

function handleDrop(e: React.DragEvent) {
    e.preventDefault()       // 阻止浏览器默认行为（打开文件）
    setIsDragOver(false)
    const file = e.dataTransfer.files[0]   // 获取拖拽的文件
    if (file) handleFileSelect(file)
}
```

**`e.preventDefault()` 在 dragover 中必须调用的原因：** 浏览器默认策略是 "不允许 drop"。如果不调用 `preventDefault()`，drop 事件根本不会触发。

### 隐藏的 file input + ref 触发

```tsx
const fileInputRef = useRef<HTMLInputElement>(null)

// 拖拽区域同时也是可点击的
<div onClick={() => fileInputRef.current?.click()}>
    拖拽文件到这里，或点击浏览
    <input
        ref={fileInputRef}     // 用 ref 引用这个 input
        type="file"
        accept={ACCEPT_STRING}
        onChange={handleInputChange}
        className="hidden"     // 隐藏原生 input（样式太丑）
    />
</div>
```

**`useRef` 在这里的作用：** 获取 DOM 元素的引用。`fileInputRef.current` 指向那个隐藏的 `<input>` 元素，调用 `.click()` 方法打开文件选择器。

### cn() 条件样式

```tsx
<div className={cn(
    // 始终应用的基础样式
    'rounded-xl border-2 border-dashed p-12 text-center',
    // 根据状态切换
    isDragOver
        ? 'border-primary-800 bg-primary-50'    // 拖入时：绿边框 + 浅绿背景
        : 'border-surface-300 bg-surface-100',  // 默认：灰边框 + 浅灰背景
)}>
```

`cn()` 是 `clsx` + `tailwind-merge` 的组合：
- `clsx` — 条件拼接 class 字符串
- `tailwind-merge` — 智能合并 Tailwind class（后者覆盖前者，如 `p-4 p-6` → `p-6`）

---

## 13. 前端角色控制 — 条件渲染

### 双重保护策略

```
前端（UI 层）：viewer 看不到上传按钮 — 用户体验友好
后端（API 层）：@Roles(OrgRole.Member) — 即使绕过前端也拦截
```

**永远不要只依赖前端做权限控制** — 任何人都可以打开浏览器开发者工具直接发 API 请求。后端是最后一道防线。

### 前端实现

```tsx
export default function DocumentListPage() {
    const { data: me } = useAuthMe()          // 获取当前登录用户

    // useAuthMe 返回的数据结构：
    // { currentOrganisation: { id, name, role: 'viewer' | 'member' | ... } }
    const role = me?.currentOrganisation?.role
    const canUpload = role !== 'viewer'

    return (
        <div>
            {/* 条件渲染 — viewer 看不到 */}
            {canUpload && (
                <button onClick={() => setUploadOpen(true)}>
                    Upload Document
                </button>
            )}
        </div>
    )
}
```

### `&&` 短路渲染

```tsx
{canUpload && <button>Upload</button>}
// canUpload = true  → 渲染 <button>
// canUpload = false → 渲染 nothing（React 忽略 false）

// 等价于：
{canUpload ? <button>Upload</button> : null}
```

---

## 14. 测试技巧 — overrideGuard 与 vi.hoisted

### 问题 1：Controller 测试的 Guard 依赖

Controller 上有 `@UseGuards(JwtAuthGuard, RolesGuard)`，这些 Guard 有自己的依赖（ConfigService、Reflector 等）。测试时如果用真实的 Guard，需要 mock 一堆依赖。

**解决方案：overrideGuard**

```ts
const module = await Test.createTestingModule({
    controllers: [DocumentsController],
    providers: [{ provide: DocumentsService, useValue: mockService }],
})
    // 把真实 Guard 替换成永远通过的假 Guard
    .overrideGuard(JwtAuthGuard).useValue({ canActivate: () => true })
    .overrideGuard(RolesGuard).useValue({ canActivate: () => true })
    .compile()
```

这样 Controller 测试只关注 "请求验证 + 调用 Service" 的逻辑，不测 Guard。Guard 的逻辑由 Guard 自己的测试覆盖。

### 问题 2：Vitest 的 vi.hoisted

```tsx
// ❌ 这样不行 — vi.mock 会被提升到文件顶部，此时 mockFn 还没定义
const mockFn = vi.fn()
vi.mock('@/hooks/use-auth-me', () => ({
    useAuthMe: () => mockFn(),   // ← 运行时 mockFn 是 undefined
}))

// ✅ 用 vi.hoisted — 变量也被提升，保证在 vi.mock 前初始化
const hoisted = vi.hoisted(() => ({
    useAuthMe: vi.fn(),
}))
vi.mock('@/hooks/use-auth-me', () => ({
    useAuthMe: () => hoisted.useAuthMe(),   // ← hoisted 已经存在
}))
```

**为什么需要这个？** 因为 `vi.mock()` 的工厂函数会被 Vitest 自动提升（hoist）到文件最顶部执行，比任何 `const` 声明都早。`vi.hoisted()` 让变量也被提升到同样的位置。

### getByRole vs queryByRole

```tsx
// "应该存在" — 找不到会抛错（测试自动失败）
expect(screen.getByRole('button', { name: /upload/i })).toBeInTheDocument()

// "不应该存在" — 找不到返回 null（不抛错）
expect(screen.queryByRole('button', { name: /upload/i })).not.toBeInTheDocument()
```

| 方法 | 找不到时 | 用于 |
|------|---------|------|
| `getByRole` | 抛错 | 断言元素**存在** |
| `queryByRole` | 返回 null | 断言元素**不存在** |
| `findByRole` | 返回 Promise | 等待元素**异步出现** |
