# LandIQ 前后端知识手册

> 基于 LQ-26（Auth Context）、LQ-141（Audit Log Schema）、LQ-105（Settings API Integration）三个 ticket 的实战经验整理。

---

## 目录

1. [项目架构总览](#1-项目架构总览)
2. [TypeScript 基础语法](#2-typescript-基础语法)
3. [Zod — 运行时数据验证](#3-zod--运行时数据验证)
4. [React 核心概念](#4-react-核心概念)
5. [React Router — 页面路由](#5-react-router--页面路由)
6. [TanStack Query — 服务器状态管理](#6-tanstack-query--服务器状态管理)
7. [react-hook-form — 表单管理](#7-react-hook-form--表单管理)
8. [API 通信 — apiFetch](#8-api-通信--apifetch)
9. [NestJS 后端架构](#9-nestjs-后端架构)
10. [TypeORM — 数据库操作](#10-typeorm--数据库操作)
11. [数据库迁移 (Migration)](#11-数据库迁移-migration)
12. [测试](#12-测试)
13. [Git 工作流](#13-git-工作流)
14. [CI/CD 流水线](#14-cicd-流水线)

---

## 1. 项目架构总览

### 什么是 Monorepo？

**通俗理解：** 把多个相关项目放在同一个 Git 仓库里管理。

想象你有一家连锁餐厅：
- `apps/portal` = 客户点餐 App（给企业用户用）
- `apps/console` = 后台管理系统（给平台管理员用）
- `apps/web` = 官网（给所有人看）
- `apps/api` = 厨房（处理所有请求）
- `packages/shared` = 供应商（大家共用的食材/配方）

```
land-iq/
├── apps/
│   ├── portal/          ← Vite + React SPA（你主要工作的地方）
│   ├── console/         ← Vite + React SPA（管理后台）
│   ├── web/             ← Next.js SSR（官网）
│   └── api/             ← NestJS（后端 API）
├── packages/
│   └── shared/          ← 共享的 Zod schema、类型、常量
├── rules/               ← 代码规范文件
└── docs/                ← 文档
```

### 前后端如何协作？

```
用户操作浏览器（Portal）
    ↓ 发 HTTP 请求
    ↓ 例如 GET /api/v1/auth/me
后端 API（NestJS）
    ↓ 查询数据库
    ↓ PostgreSQL
    ↓ 返回 JSON
浏览器收到数据 → 渲染页面
```

### packages/shared 的作用

前后端都需要知道"数据长什么样"，所以把数据定义放在 shared 包里：

```ts
// packages/shared/src/schemas/auth.schema.ts
// 前端用它验证表单，后端用它验证请求体
export const profileSchema = z.object({
    firstName: z.string().min(1).max(50),
    lastName: z.string().min(1).max(50),
})
```

---

## 2. TypeScript 基础语法

### 2.1 类型注解

```ts
// 基本类型
const name: string = 'John'
const age: number = 25
const isAdmin: boolean = false

// 数组
const tags: string[] = ['urgent', 'finance']

// 可选属性（可以有也可以没有）
interface User {
    id: string
    email: string
    phone?: string      // ← ? 表示可选，可能是 string 也可能是 undefined
}

// nullable（明确可以是 null）
interface AuditLog {
    userId: string | null  // ← 一定有这个字段，但值可以是 null
}
```

**可选 vs nullable 的区别：**
```ts
// phone?: string     → { id: '1', email: 'a@b.com' }                 ✅ 没有 phone 字段也行
// phone: string|null → { id: '1', email: 'a@b.com', phone: null }    ✅ 必须有 phone 字段，值可以是 null
```

### 2.2 解构赋值 (Destructuring)

```ts
// 对象解构 — 从对象中取出需要的字段
const user = { firstName: 'John', lastName: 'Smith', email: 'john@test.com' }
const { firstName, lastName } = user
// firstName = 'John', lastName = 'Smith'

// 解构 + 重命名
const { firstName: name } = user
// name = 'John'

// 解构 + 剩余参数（LQ-105 中用到）
const formData = { currentPassword: '123', newPassword: '456', confirmPassword: '456' }
const { confirmPassword: _confirm, ...payload } = formData
// _confirm = '456'（不需要发给后端，加 _ 前缀表示"我知道但不用"）
// payload = { currentPassword: '123', newPassword: '456' }（发给后端的数据）
```

### 2.3 泛型 (Generics)

```ts
// 泛型就像"占位符"——先不决定类型，用的时候再指定
// 就像餐厅菜单上写"今日特价：____"，等当天再填具体的菜

// 没有泛型 — 只能处理一种类型
function getFirst(arr: string[]): string {
    return arr[0]
}

// 有泛型 — 可以处理任何类型
function getFirst<T>(arr: T[]): T {
    return arr[0]
}
getFirst<string>(['a', 'b'])   // 返回 string
getFirst<number>([1, 2, 3])    // 返回 number

// 实际项目中的用法（LQ-105）：
apiFetch<PortalMeUser>('/auth/me')
// 意思是：发请求到 /auth/me，返回的数据类型是 PortalMeUser
```

### 2.4 类型推导

```ts
// z.infer 从 Zod schema 自动推导出 TypeScript 类型
// 这样你不需要手写类型定义，避免 schema 和类型不一致

import { z } from 'zod'

const profileSchema = z.object({
    firstName: z.string(),
    lastName: z.string(),
})

// 自动推导出：type ProfileFormData = { firstName: string; lastName: string }
type ProfileFormData = z.infer<typeof profileSchema>
```

---

## 3. Zod — 运行时数据验证

### 什么是 Zod？

**通俗理解：** TypeScript 只在编译时检查类型（写代码时），但运行时（用户实际操作时）不检查。Zod 在运行时也检查。

比喻：TypeScript 是安检门口的"规则告示牌"（告诉你不能带什么），Zod 是安检员（真的翻你包检查）。

### 3.1 基本用法（LQ-141 中用到）

```ts
import { z } from 'zod'

// 定义一个 schema（数据的"形状规则"）
const auditLogSchema = z.object({
    id: z.string().uuid(),           // 必须是 UUID 格式的字符串
    action: z.string(),              // 任意字符串
    entityType: z.string().nullable(), // 字符串或 null
    details: z.record(z.string(), z.unknown()).default({}),  // 键值对，默认空对象
    createdAt: z.coerce.date(),      // 自动把字符串转成 Date 对象
})
```

### 3.2 验证方法

```ts
// 方法 1：parse — 验证失败直接抛错误（程序崩溃）
const result = auditLogSchema.parse(someData)
// 如果 someData 格式不对 → 抛出 ZodError

// 方法 2：safeParse — 验证失败不抛错，返回 { success: false, error: ... }
const result = auditLogSchema.safeParse(someData)
if (result.success) {
    console.log(result.data)  // 验证通过，拿到数据
} else {
    console.log(result.error) // 验证失败，拿到错误信息
}
```

**什么时候用哪个？**
- `parse` — 你确定数据应该是对的（内部数据传递），出错说明有 bug
- `safeParse` — 数据来自外部（用户输入、API 响应），出错是正常情况

### 3.3 常用验证规则

```ts
// 字符串
z.string()                    // 任意字符串
z.string().min(1)             // 至少 1 个字符（不能为空）
z.string().max(50)            // 最多 50 个字符
z.string().email()            // 必须是邮箱格式
z.string().uuid()             // 必须是 UUID 格式

// 数字
z.number()                    // 任意数字
z.number().int()              // 必须是整数
z.number().min(1)             // 最小值 1
z.number().max(100)           // 最大值 100

// 类型转换（coerce）— 用于 URL 查询参数
z.coerce.number()             // 把 "3" 转成 3
z.coerce.date()               // 把 "2026-01-15" 转成 Date 对象

// 可选 vs 默认值
z.string().optional()         // 可以不传这个字段
z.string().nullable()         // 可以传 null
z.number().default(20)        // 不传时默认为 20

// 组合
z.coerce.number().int().min(1).max(100).default(20)
// 翻译：把传入值转成数字 → 必须是整数 → 最小1 → 最大100 → 不传默认20
// 这在 LQ-141 的分页查询中用到（page 和 limit 参数）
```

### 3.4 z.coerce — 自动类型转换（LQ-141 重点）

```ts
// 问题：URL 查询参数永远是字符串
// 比如 /api/v1/audit-logs?page=3&limit=50
// 后端收到的是 { page: "3", limit: "50" } ← 全是字符串！

// 不用 coerce：
z.number().parse("3")         // ❌ 报错！"3" 不是 number

// 用 coerce：
z.coerce.number().parse("3")  // ✅ 自动转成 3

// 实际应用（LQ-141）：
const auditLogQuerySchema = z.object({
    page: z.coerce.number().int().min(1).default(1),
    limit: z.coerce.number().int().min(1).max(100).default(20),
    action: z.string().optional(),
    userId: z.string().uuid().optional(),
    dateFrom: z.coerce.date().optional(),
    dateTo: z.coerce.date().optional(),
})

// 用户请求：GET /audit-logs?page=2&limit=50&userId=abc-123
// parse 后得到：{ page: 2, limit: 50, userId: 'abc-123', action: undefined, ... }
```

### 3.5 .refine() — 自定义验证（LQ-105 中用到）

```ts
// 有些验证规则不能用单个字段表达，比如"两个密码必须一致"
const changePasswordSchema = z
    .object({
        currentPassword: z.string().min(1),
        newPassword: z.string().min(8),
        confirmPassword: z.string().min(1),
    })
    .refine(
        (data) => data.newPassword === data.confirmPassword,  // 验证函数
        {
            message: 'Passwords do not match',                // 错误信息
            path: ['confirmPassword'],                         // 错误显示在哪个字段
        },
    )

// data.newPassword = "abc12345"
// data.confirmPassword = "abc12345" → ✅ 通过
// data.confirmPassword = "xyz99999" → ❌ 失败，错误显示在 confirmPassword 字段下
```

### 3.6 在项目中的位置

```
packages/shared/src/schemas/
├── auth.schema.ts        ← 登录、注册、改密码、profile 的 schema
├── audit-log.schema.ts   ← 审计日志的 schema（LQ-141）
├── folder.schema.ts      ← 文件夹的 schema
├── document.schema.ts    ← 文档的 schema
└── ...

使用方式：
import { profileSchema, type ProfileFormData } from '@landiq/shared'
```

---

## 4. React 核心概念

### 4.1 组件 (Component)

```tsx
// 组件 = 一个返回 HTML（JSX）的函数
// 就像乐高积木——每个积木是一个组件，拼在一起组成页面

// 最简单的组件
function Greeting() {
    return <h1>Hello!</h1>
}

// 带参数的组件（props = 传进来的数据）
interface ButtonProps {
    label: string
    onClick: () => void
    disabled?: boolean
}

function SaveButton({ label, onClick, disabled }: ButtonProps) {
    return (
        <button onClick={onClick} disabled={disabled}>
            {label}
        </button>
    )
}

// 使用组件
<SaveButton label="Save Changes" onClick={() => save()} disabled={false} />
```

### 4.2 useState — 组件内部状态

```tsx
// useState 让组件"记住"一些数据
// 就像你脑子里记住"灯现在是开着的还是关着的"

import { useState } from 'react'

function LightSwitch() {
    // isOn = 当前值, setIsOn = 修改值的函数
    const [isOn, setIsOn] = useState(false)  // 初始值 false

    return (
        <button onClick={() => setIsOn(!isOn)}>
            灯: {isOn ? '开' : '关'}
        </button>
    )
}

// LQ-105 中的实际用法：
const [showCurrent, setShowCurrent] = useState(false)  // 控制密码是否可见
const [avatarPreview, setAvatarPreview] = useState<string | null>(null)  // 头像预览 URL
```

### 4.3 useEffect — 副作用处理

```tsx
// useEffect = "当某个东西变化时，做点什么"
// 就像设了一个闹钟："当快递到了（数据变化），帮我开门（执行操作）"

import { useEffect } from 'react'

// 语法：useEffect(做什么, [监听什么])
useEffect(() => {
    console.log('name 变了！')
}, [name])  // ← 只有 name 变化时才执行

// LQ-105 中的实际用法：
// 当用户数据从服务器返回时，填充表单
useEffect(() => {
    if (me) {
        reset({
            firstName: me.firstName ?? '',
            lastName: me.lastName ?? '',
        })
    }
}, [me, reset])
// 解读：
// - [me, reset] = 监听 me 和 reset 的变化
// - 当 me 从 undefined 变成真实用户数据时，执行里面的代码
// - reset() 把表单字段更新为服务器返回的值

// 清理函数（return 里的代码在组件销毁时执行）
useEffect(() => {
    return () => {
        if (avatarPreview) {
            URL.revokeObjectURL(avatarPreview)  // 释放内存
        }
    }
}, [avatarPreview])
```

### 4.4 forwardRef — 传递 ref（LQ-105 中的 InputField）

```tsx
// 问题：React 组件默认不能接收 ref
// ref 用于直接操作 DOM 元素（比如让 input 获得焦点）

// InputField 需要 forwardRef 是因为 react-hook-form 的 register()
// 返回一个 ref，需要传给底层的 <input> 元素

export const InputField = forwardRef<HTMLInputElement, InputFieldProps>(
    function InputField({ label, error, id, ...props }, ref) {
        const generatedId = useId()          // 自动生成唯一 ID
        const inputId = id ?? generatedId    // 优先用传入的 id，没有就用自动生成的

        return (
            <div>
                {/* htmlFor + id 关联 label 和 input，点 label 也能聚焦到 input */}
                <label htmlFor={inputId}>{label}</label>
                <input
                    id={inputId}
                    ref={ref}        // ← 把 ref 传给真正的 <input>
                    {...props}       // ← 展开其他所有 props
                />
                {error && <p className="text-danger">{error}</p>}
            </div>
        )
    },
)
```

### 4.5 条件渲染

```tsx
// React 中根据条件显示不同内容的几种方式

// 方式 1：&& 短路（条件为 true 才显示）
{isDirty && <button>Save Changes</button>}
// 如果 isDirty = true → 显示按钮
// 如果 isDirty = false → 什么都不显示

// 方式 2：三元表达式（二选一）
{isLoading ? <Skeleton /> : <RealContent />}
// 加载中显示骨架屏，加载完显示真实内容

// 方式 3：提前 return（LQ-105 中用到）
function ProfileForm() {
    const { data: me, isLoading } = useAuthMe()

    if (isLoading) {
        return <ProfileFormSkeleton />  // ← 加载中直接返回骨架屏，下面的代码不执行
    }

    // 下面是正常的表单渲染...
    return <form>...</form>
}

// 方式 4：?? 空值合并（null/undefined 时用默认值）
{me?.currentOrganisation?.name ?? 'No organisation'}
// 如果 me 或 currentOrganisation 或 name 是 null/undefined → 显示 'No organisation'
// 否则显示真实的组织名称
```

---

## 5. React Router — 页面路由

### 什么是路由？

**通俗理解：** 用户在浏览器地址栏输入不同的 URL，看到不同的页面。路由就是"URL → 页面"的对应关系。

```
/login          → 登录页面
/dashboard      → 仪表盘
/documents      → 文档中心
/settings       → 设置页面（有子路由）
  /settings/profile       → 个人资料
  /settings/password      → 修改密码
  /settings/notifications → 通知设置
```

### 5.1 路由配置（LQ-105 中修改过）

```tsx
// apps/portal/src/App.tsx
const router = createBrowserRouter([
    // 公开页面（不需要登录）
    { path: '/login', element: <LoginPage /> },
    { path: '/register', element: <RegisterPage /> },

    // 需要登录的页面
    {
        element: <RequireAuth />,      // ← 登录守卫，未登录会跳转到 /login
        children: [
            {
                element: <AppShell />,  // ← 带 Sidebar 的布局壳
                children: [
                    { path: 'dashboard', element: <DashboardPage /> },
                    { path: 'documents', element: <DocumentListPage /> },
                    {
                        path: 'settings',
                        element: <SettingsLayout />,    // ← Settings 的 tab 导航
                        children: [
                            // index: true 表示访问 /settings 时默认跳转到 /settings/profile
                            { index: true, element: <Navigate to="profile" replace /> },
                            { path: 'profile', element: <ProfileForm /> },
                            { path: 'password', element: <PasswordForm /> },
                            { path: 'notifications', element: <NotificationPreferencesForm /> },
                        ],
                    },
                ],
            },
        ],
    },
])
```

### 5.2 嵌套路由 + Outlet

```tsx
// 嵌套路由的关键概念：父路由用 <Outlet /> 标记"子页面渲染在哪里"
// 就像一个画框，子路由是画框里的画

// SettingsLayout（父路由） — 包含 tab 导航
function SettingsLayout() {
    return (
        <div>
            <h1>Settings</h1>
            <nav>
                <SettingsTab to="profile" label="Profile" />
                <SettingsTab to="password" label="Password" />
                <SettingsTab to="notifications" label="Notifications" />
            </nav>
            <Outlet />  {/* ← 子路由的内容渲染在这里 */}
        </div>
    )
}

// 用户访问 /settings/profile 时：
// 1. 渲染 SettingsLayout（tab 导航）
// 2. <Outlet /> 的位置渲染 <ProfileForm />
```

### 5.3 breadcrumb（面包屑导航）

```tsx
// handle 对象里的 breadcrumb 用于生成页面路径导航
// 例如：Portal > Settings > Profile

{
    path: 'profile',
    element: <ProfileForm />,
    handle: { breadcrumb: 'Profile' },  // ← 面包屑显示的文字
}
```

---

## 6. TanStack Query — 服务器状态管理

### 什么是"服务器状态"？

**通俗理解：** 数据存在服务器上，前端只是"借来看看"。这类数据有几个特点：
1. 你不拥有它（服务器才是真正的主人）
2. 可能过期（别人可能同时在改）
3. 需要异步获取（要等网络请求）

**例子：** 用户信息、文档列表、审计日志 — 这些都是服务器状态。

### 6.1 useQuery — 读取数据

```tsx
// useQuery = "去服务器拿数据，然后帮我管着"
// 它会自动处理：加载中、成功、失败、缓存、自动刷新

import { useQuery } from '@tanstack/react-query'

// LQ-105 中的实际代码：
export function useAuthMe() {
    return useQuery({
        queryKey: ['auth', 'me'],              // 缓存的"钥匙"
        queryFn: () => apiFetch<PortalMeUser>('/auth/me'),  // 怎么获取数据
        staleTime: 60_000,                     // 60 秒内认为数据是新鲜的，不重新请求
        retry: false,                          // 失败不自动重试
    })
}

// 在组件中使用：
function ProfileForm() {
    const { data: me, isLoading, error } = useAuthMe()
    //       ↑ 数据    ↑ 是否加载中   ↑ 错误信息

    if (isLoading) return <Skeleton />
    if (error) return <p>出错了</p>
    return <p>Hello, {me.firstName}</p>
}
```

**queryKey 是什么？** 缓存的"标签"。

```tsx
// 就像超市货架上的标签，同样标签的东西放在一起

queryKey: ['auth', 'me']           // 当前用户信息
queryKey: ['documents', { page: 1 }]  // 第 1 页文档
queryKey: ['documents', { page: 2 }]  // 第 2 页文档（不同的缓存）

// 刷新时可以模糊匹配：
queryClient.invalidateQueries({ queryKey: ['documents'] })
// 所有以 ['documents'] 开头的缓存都会被标记为"过期"
```

### 6.2 useMutation — 修改数据

```tsx
// useMutation = "我要改服务器上的数据"
// 不会自动执行，需要手动调用 .mutate()

import { useMutation, useQueryClient } from '@tanstack/react-query'

// LQ-105 中的实际代码：
export function useUpdateProfile() {
    const queryClient = useQueryClient()

    return useMutation({
        // mutationFn：怎么发请求
        mutationFn: (data: ProfileFormData) =>
            apiFetch<PortalMeUser>('/auth/me', {
                method: 'PATCH',
                body: JSON.stringify(data),
            }),
        // onSuccess：请求成功后做什么
        onSuccess: () => {
            // 告诉所有 useAuthMe() "数据过期了，重新获取"
            queryClient.invalidateQueries({ queryKey: ['auth', 'me'] })
        },
    })
}

// 在组件中使用：
function ProfileForm() {
    const updateProfile = useUpdateProfile()

    function onSubmit(data: ProfileFormData) {
        updateProfile.mutate(data, {
            onSuccess: () => {
                toast.success('Profile updated successfully')
                reset(data)              // 重置表单的 dirty 状态
            },
            onError: (err) => {
                toast.error(err.message)  // 显示错误信息
            },
        })
    }

    return (
        <button
            disabled={updateProfile.isPending}  // 请求中禁用按钮
        >
            {updateProfile.isPending ? 'Saving...' : 'Save Changes'}
        </button>
    )
}
```

### 6.3 useQuery vs useMutation 对比

```
                useQuery              useMutation
用途            读取数据               修改数据
HTTP 方法       GET                   POST / PATCH / PUT / DELETE
自动执行？      ✅ 组件挂载时自动执行  ❌ 需要手动调用 .mutate()
缓存？          ✅ 自动缓存            ❌ 不缓存
重试？          ✅ 可配置              ❌ 默认不重试
返回值          { data, isLoading }   { mutate, isPending }
```

### 6.4 数据流完整示例

```
1. 用户打开 /settings/profile
2. ProfileForm 组件渲染
3. useAuthMe() 自动调用 GET /auth/me
4. isLoading = true → 显示 ProfileFormSkeleton
5. 数据返回 → isLoading = false, data = { firstName: 'John', ... }
6. useEffect 触发 → reset() 填充表单字段
7. 用户修改名字为 "Jane" → isDirty = true → Save 按钮出现
8. 用户点击 Save
9. updateProfile.mutate({ firstName: 'Jane', lastName: 'Smith' })
10. isPending = true → 按钮显示 "Saving..."
11. PATCH /auth/me 请求发出
12. 成功 → onSuccess 触发
13.   ├─ hooks 层：invalidateQueries(['auth', 'me']) → 重新获取最新数据
14.   ├─ 组件层：toast.success('Profile updated successfully')
15.   └─ 组件层：reset(data) → isDirty = false → Save 按钮消失
16. Sidebar 上的用户名也自动更新（因为它也用了 useAuthMe()）
```

### 6.5 invalidateQueries — 为什么需要？

```tsx
// 场景：用户改了名字 "John" → "Jane"
// 如果不 invalidate：

// Sidebar 显示：John（旧缓存）
// ProfileForm 显示：Jane（刚提交的数据）
// ← 不一致！

// invalidateQueries 后：
// Sidebar 重新 GET /auth/me → 显示 Jane
// ProfileForm 也显示 Jane
// ← 一致！

queryClient.invalidateQueries({ queryKey: ['auth', 'me'] })
// 翻译："所有用了 ['auth', 'me'] 这个 queryKey 的组件，你们的数据过期了，重新请求！"
```

---

## 7. react-hook-form — 表单管理

### 为什么需要表单库？

如果没有表单库，你需要手动管理每个输入框的值、验证、错误信息、提交状态……

```tsx
// ❌ 不用表单库 — 手动管理（很繁琐）
function LoginForm() {
    const [email, setEmail] = useState('')
    const [password, setPassword] = useState('')
    const [emailError, setEmailError] = useState('')
    const [passwordError, setPasswordError] = useState('')

    function validate() {
        if (!email) setEmailError('Email is required')
        if (!password) setPasswordError('Password is required')
        // ... 很多验证逻辑
    }
    // 想象一下 10 个字段的表单......
}

// ✅ 用 react-hook-form — 自动管理
function LoginForm() {
    const { register, handleSubmit, formState: { errors } } = useForm({
        resolver: zodResolver(loginSchema),  // Zod 自动验证
    })
    // 搞定！
}
```

### 7.1 核心 API

```tsx
import { useForm } from 'react-hook-form'
import { zodResolver } from '@hookform/resolvers/zod'
import { profileSchema, type ProfileFormData } from '@landiq/shared'

function ProfileForm() {
    const {
        register,     // 注册输入框（告诉 form 这个 input 归我管）
        handleSubmit,  // 包装 onSubmit（自动验证后才调用）
        reset,         // 重置表单（恢复到初始值 或 设置新值）
        formState: {
            errors,    // 每个字段的错误信息 { firstName: { message: '...' } }
            isDirty,   // 表单是否被修改过（和初始值不同）
            isValid,   // 所有字段是否都通过验证
        },
    } = useForm<ProfileFormData>({
        resolver: zodResolver(profileSchema),  // 用 Zod schema 做验证
        defaultValues: {                        // 初始值
            firstName: '',
            lastName: '',
        },
        mode: 'onChange',  // 每次输入都验证（而不是提交时才验证）
    })

    // register 的用法：
    return (
        <form onSubmit={handleSubmit(onSubmit)}>
            <InputField
                label="First Name"
                {...register('firstName')}
                // register('firstName') 返回 { name, ref, onChange, onBlur }
                // ...展开后传给 input，form 就能监控这个输入框了
                error={errors.firstName?.message}
            />
        </form>
    )
}
```

### 7.2 reset() 的两种用法

```tsx
// 用法 1：恢复到 defaultValues
reset()
// 表单回到 { firstName: '', lastName: '' }

// 用法 2：设置新的值（LQ-105 中用到）
reset({ firstName: 'John', lastName: 'Smith' })
// 表单变成 { firstName: 'John', lastName: 'Smith' }
// 并且 isDirty 变成 false（因为"当前值 = 新的初始值"）

// 实际场景：
// 1. 数据从服务器返回时，填充表单
useEffect(() => {
    if (me) {
        reset({ firstName: me.firstName ?? '', lastName: me.lastName ?? '' })
    }
}, [me, reset])

// 2. 保存成功后，更新初始值（这样 isDirty 变成 false，Save 按钮消失）
function onSubmit(data: ProfileFormData) {
    updateProfile.mutate(data, {
        onSuccess: () => {
            reset(data)  // ← 把刚提交的数据设为新的初始值
            toast.success('Saved!')
        },
    })
}
```

### 7.3 zodResolver 的工作流程

```
用户输入 → react-hook-form 收集值 → zodResolver 用 Zod schema 验证
                                        ↓
                                验证通过 → 调用 onSubmit(data)
                                验证失败 → 更新 errors 对象 → 显示错误信息
```

---

## 8. API 通信 — apiFetch

### 什么是 apiFetch？

项目里自己封装的 HTTP 请求函数，所有前端到后端的请求都通过它。

**为什么不直接用 fetch？** 因为每个请求都需要做一些重复的事情：
1. 加上 JWT token（身份验证）
2. 加上 Content-Type header
3. 处理 401 错误（token 过期自动刷新）
4. 解析 JSON 响应
5. 提取 `data` 字段（后端返回 `{ code: 0, message: 'ok', data: {...} }`）

### 8.1 使用方式

```tsx
import { apiFetch } from '@/lib/api-client'

// GET 请求（默认）
const user = await apiFetch<PortalMeUser>('/auth/me')

// PATCH 请求（更新）
const updated = await apiFetch<PortalMeUser>('/auth/me', {
    method: 'PATCH',
    body: JSON.stringify({ firstName: 'Jane', lastName: 'Smith' }),
})

// POST 请求（创建）
await apiFetch<void>('/auth/change-password', {
    method: 'POST',
    body: JSON.stringify({ currentPassword: '旧密码', newPassword: '新密码' }),
})
```

### 8.2 后端响应格式

```json
// 后端所有接口都返回这个格式（response envelope）：
{
    "code": 0,          // 0 = 成功，非 0 = 错误
    "message": "ok",    // 描述信息
    "data": {           // 实际数据（apiFetch 自动提取这个）
        "id": "u-1",
        "firstName": "John",
        "email": "john@test.com"
    }
}

// apiFetch 内部做的事：
// 1. 发请求
// 2. 解析 JSON
// 3. 检查 code === 0
// 4. 返回 data 字段 ← 你拿到的就是这个
```

### 8.3 错误处理

```tsx
// apiFetch 在以下情况抛出 ApiRequestError：
// 1. HTTP 状态码不是 2xx（如 404, 500）
// 2. 响应体中 code !== 0

try {
    await apiFetch('/auth/me')
} catch (err) {
    if (err instanceof ApiRequestError) {
        console.log(err.message)   // "Not found"
        console.log(err.status)    // 404
        console.log(err.code)      // null 或后端自定义错误码
    }
}

// 在 useMutation 中，错误会传给 onError 回调：
updateProfile.mutate(data, {
    onError: (err) => {
        toast.error(err.message || 'Failed to update profile')
    },
})
```

### 8.4 自动 Token 刷新

```
用户请求 GET /auth/me
    ↓ apiFetch 自动加 Authorization: Bearer <accessToken>
    ↓
后端返回 401（token 过期）
    ↓ apiFetch 自动调 POST /auth/refresh（用 httpOnly cookie 里的 refreshToken）
    ↓
刷新成功 → 拿到新 accessToken → 用新 token 重试原请求
刷新失败 → 跳转到 /login 页面
```

---

## 9. NestJS 后端架构

### 什么是 NestJS？

**通俗理解：** NestJS 是一个后端框架，帮你组织代码。它的核心思想是：**每个功能模块分成三层**。

```
Controller（控制器）  ← 接收 HTTP 请求，分发给 Service
    ↓
Service（服务层）     ← 处理业务逻辑
    ↓
Repository（数据层）  ← 操作数据库
```

**餐厅比喻：**
- Controller = 服务员（接收点单、端菜上桌）
- Service = 厨师（做菜的核心逻辑）
- Repository = 仓库管理员（从冰箱/库房取食材）

### 9.1 Module — 功能模块

```ts
// 每个功能都是一个 Module，告诉 NestJS "我有哪些部件"
// apps/api/src/auth/auth.module.ts

@Module({
    imports: [TypeOrmModule.forFeature([UserEntity])],  // 需要访问哪些数据库表
    controllers: [AuthController],                       // 有哪些 Controller
    providers: [AuthService],                             // 有哪些 Service
    exports: [AuthService],                               // 允许其他 Module 使用我的 Service
})
export class AuthModule {}
```

### 9.2 Controller — 路由处理

```ts
// Controller 定义 HTTP 接口
// apps/api/src/auth/auth.controller.ts

@Controller('auth')  // 所有路由前缀为 /api/v1/auth
export class AuthController {

    // 依赖注入：NestJS 自动把 AuthService 实例传进来
    constructor(private readonly authService: AuthService) {}

    @Post('login')   // POST /api/v1/auth/login
    async login(@Body() dto: LoginDto) {
        //   @Body() = 从请求体中取数据
        //   dto 已经被 Zod 自动验证过了
        return this.authService.login(dto)
    }

    @Get('me')       // GET /api/v1/auth/me
    async getMe(@CurrentUser() user: JwtPayload) {
        //   @CurrentUser() = 从 JWT token 中提取当前用户信息
        return this.authService.getProfile(user.sub)
    }

    @Patch('me')     // PATCH /api/v1/auth/me（LQ-105 前端调的就是这个）
    async updateProfile(
        @CurrentUser() user: JwtPayload,
        @Body() dto: UpdateProfileDto,
    ) {
        return this.authService.updateProfile(user.sub, dto)
    }
}
```

### 9.3 Service — 业务逻辑

```ts
// Service 包含真正的"做事"逻辑
// apps/api/src/auth/auth.service.ts

@Injectable()  // 告诉 NestJS 这个类可以被注入到其他地方
export class AuthService {

    constructor(
        @InjectRepository(UserEntity)
        private readonly userRepo: Repository<UserEntity>,
        //   userRepo = TypeORM 的数据库操作对象
    ) {}

    async getProfile(userId: string) {
        const user = await this.userRepo.findOne({ where: { id: userId } })
        if (!user) throw new NotFoundException('User not found')
        return user
    }

    async updateProfile(userId: string, dto: UpdateProfileDto) {
        await this.userRepo.update(userId, {
            firstName: dto.firstName,
            lastName: dto.lastName,
        })
        return this.getProfile(userId)
    }
}
```

### 9.4 DTO — 数据传输对象

```ts
// DTO 是 Controller 接收的数据格式
// 通过 createZodDto 把 Zod schema 转成 NestJS 能理解的 DTO 类

// apps/api/src/auth/dto/update-profile.dto.ts
import { createZodDto } from 'nestjs-zod'
import { profileSchema } from '@landiq/shared'

export class UpdateProfileDto extends createZodDto(profileSchema) {}
// 这一行自动做了两件事：
// 1. 自动验证请求体（不合法就返回 400）
// 2. 自动生成 Swagger 文档
```

### 9.5 装饰器 (Decorators)

```ts
// 装饰器 = 给类/方法/参数贴"标签"，告诉 NestJS 怎么处理它们
// 用 @ 符号标记

@Controller('auth')    // 这个类是一个 Controller，路由前缀 /auth
@Injectable()          // 这个类可以被依赖注入
@Post('login')         // 这个方法处理 POST 请求
@Get('me')             // 这个方法处理 GET 请求
@Patch('me')           // 这个方法处理 PATCH 请求
@Body()                // 从请求体取数据
@CurrentUser()         // 从 JWT 取当前用户
@Public()              // 这个接口不需要登录
@Roles('admin')        // 只有 admin 角色才能访问
```

---

## 10. TypeORM — 数据库操作

### 什么是 ORM？

**通俗理解：** ORM（Object-Relational Mapping）让你用 TypeScript 代码操作数据库，不用直接写 SQL。

```ts
// 不用 ORM — 直接写 SQL：
const result = await db.query('SELECT * FROM users WHERE id = $1', [userId])

// 用 TypeORM — 写 TypeScript：
const user = await userRepo.findOne({ where: { id: userId } })
```

### 10.1 Entity — 定义数据库表

```ts
// Entity = 数据库表的 TypeScript 描述
// 一个 Entity 类 = 一张数据库表，每个属性 = 一个列

// apps/api/src/audit/entities/audit-log.entity.ts（LQ-141 中读过）
@Entity('audit_logs')  // 表名：audit_logs
export class AuditLogEntity {

    @PrimaryGeneratedColumn('uuid')  // 主键，UUID 自动生成
    id!: string

    @Column({ type: 'uuid', nullable: true })  // UUID 类型，可以为 null
    organisationId!: string | null

    @Column({ type: 'varchar' })  // 字符串，不可为 null
    action!: string

    @Column({ type: 'jsonb', default: {} })  // JSONB 类型（PostgreSQL 的 JSON）
    details!: Record<string, unknown>

    @Column({ type: 'inet', nullable: true })  // IP 地址类型
    ipAddress!: string | null

    @CreateDateColumn()  // 自动填充创建时间
    createdAt!: Date

    // 注意：审计日志没有 updatedAt（因为是只追加的，不修改）

    // 外键关系
    @ManyToOne(() => UserEntity)
    @JoinColumn({ name: 'user_id' })  // 数据库中的列名是 user_id
    user!: UserEntity | null

    // 索引（加速查询）
    @Index('idx_audit_logs_organisation_id')
    organisationId!: string
}
```

### 10.2 三个命名规则

```
数据库层（PostgreSQL）  → snake_case
    表名：audit_logs, organisation_members
    列名：organisation_id, created_at, user_id

Entity 层（TypeScript） → camelCase
    类名：AuditLogEntity
    属性：organisationId, createdAt, userId

API 层（JSON）         → camelCase
    字段：organisationId, createdAt, userId
```

### 10.3 三件套规则

```
每次修改数据库，必须同时提交三个文件：

1. Entity 文件     → apps/api/src/{module}/entities/{name}.entity.ts
   定义表结构

2. Migration 文件  → apps/api/src/database/migrations/{timestamp}_{name}.ts
   告诉数据库如何从旧结构变成新结构

3. Zod Schema     → packages/shared/src/schemas/{name}.schema.ts
   定义数据验证规则（前后端共用）

缺任何一个，PR 就是不完整的！
```

---

## 11. 数据库迁移 (Migration)

### 什么是 Migration？

**通俗理解：** Migration 是数据库的"版本控制"。就像 Git 记录代码变化一样，Migration 记录数据库结构的变化。

```
Migration 1: 创建 users 表
Migration 2: 给 users 表加 phone 列
Migration 3: 创建 audit_logs 表
Migration 4: 给 audit_logs 加索引
```

每个 Migration 都有两个方向：
- `up()` — 执行变更（创建表、加列）
- `down()` — 撤销变更（删表、删列）

### 11.1 Migration 代码示例

```ts
// apps/api/src/database/migrations/1776778517058-AlignEntitiesToPrd.ts
export class AlignEntitiesToPrd1776778517058 implements MigrationInterface {

    // up = 执行变更
    async up(queryRunner: QueryRunner): Promise<void> {
        await queryRunner.query(`
            CREATE TABLE "audit_logs" (
                "id" uuid NOT NULL DEFAULT gen_random_uuid(),
                "organisation_id" uuid,
                "user_id" uuid,
                "action" varchar NOT NULL,
                "entity_type" varchar,
                "entity_id" uuid,
                "details" jsonb NOT NULL DEFAULT '{}',
                "ip_address" inet,
                "user_agent" varchar,
                "created_at" TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT now(),
                CONSTRAINT "PK_audit_logs" PRIMARY KEY ("id")
            )
        `)
    }

    // down = 撤销变更
    async down(queryRunner: QueryRunner): Promise<void> {
        await queryRunner.query(`DROP TABLE "audit_logs"`)
    }
}
```

### 11.2 生成 Migration

```bash
# 不要手写 migration！从 Entity 自动生成：
pnpm --filter api db:migration:generate -- src/database/migrations/AddPhoneToUsers

# 这个命令会：
# 1. 读取所有 Entity 文件
# 2. 对比当前数据库结构
# 3. 自动生成差异的 SQL
```

### 11.3 LQ-141 的教训 — 重复 Migration

```
问题：AlignEntitiesToPrd 已经创建了 audit_logs 表
      我们又写了一个 CreateAuditLogs migration 来创建同一张表
      → CI 报错："relation audit_logs already exists"

解决：删掉重复的 migration 文件

教训：写 migration 前，先检查表是否已经存在！
```

---

## 12. 测试

### 12.1 前端测试（Vitest + React Testing Library）

```tsx
// 文件命名：*.test.tsx（前端用 Vitest）
// 位置：和源文件放在一起（co-located）

// ProfileForm.tsx     ← 源文件
// ProfileForm.test.tsx ← 测试文件

import '@testing-library/jest-dom/vitest'           // 扩展 expect（如 toBeInTheDocument）
import { render, screen, waitFor } from '@testing-library/react'
import userEvent from '@testing-library/user-event'  // 模拟用户操作
import { describe, expect, it, vi } from 'vitest'   // 测试框架 API
```

### 12.2 Mock — 模拟依赖

```tsx
// Mock = "假的替身"
// 测试 ProfileForm 时，我们不想真的去调 API，所以用 mock 替代

// vi.hoisted — 在所有 import 之前执行（确保 mock 生效）
const hoisted = vi.hoisted(() => ({
    useAuthMe: vi.fn(),    // 创建一个"假函数"
    apiFetch: vi.fn(),
}))

// vi.mock — 告诉 Vitest "当代码 import 这个模块时，给它假的"
vi.mock('@/hooks/use-auth-me', () => ({
    useAuthMe: () => hoisted.useAuthMe(),
}))

vi.mock('@/lib/api-client', () => ({
    apiFetch: (...args: unknown[]) => hoisted.apiFetch(...args),
}))

vi.mock('sonner', () => ({
    toast: { success: vi.fn(), error: vi.fn() },
}))

// 在每个测试中控制 mock 返回什么：
it('displays user data after loading', () => {
    hoisted.useAuthMe.mockReturnValue({
        data: { firstName: 'John', lastName: 'Smith', email: 'john@test.com' },
        isLoading: false,
    })
    // 现在 useAuthMe() 会返回上面的假数据
})
```

### 12.3 renderWithProviders — 测试环境搭建

```tsx
// React 组件需要各种 Provider 才能运行
// 就像鱼需要水才能活 — 我们需要提供"水"

function renderWithProviders() {
    const queryClient = new QueryClient({
        defaultOptions: {
            queries: { retry: false },    // 测试中不重试
            mutations: { retry: false },
        },
    })
    return render(
        <QueryClientProvider client={queryClient}>  {/* TanStack Query 需要 */}
            <MemoryRouter>                            {/* React Router 需要 */}
                <ProfileForm />
            </MemoryRouter>
        </QueryClientProvider>,
    )
}
```

### 12.4 测试写法

```tsx
describe('ProfileForm', () => {

    // 测试 1：加载状态
    it('shows skeleton while loading', () => {
        hoisted.useAuthMe.mockReturnValue({ data: undefined, isLoading: true })
        renderWithProviders()

        // 骨架屏时不应该有表单字段
        expect(screen.queryByLabelText('First Name')).not.toBeInTheDocument()
    })

    // 测试 2：数据显示
    it('displays user data after loading', async () => {
        hoisted.useAuthMe.mockReturnValue({ data: mockUser, isLoading: false })
        renderWithProviders()

        // waitFor 等待异步操作完成（useEffect 填充表单需要时间）
        await waitFor(() => {
            expect(screen.getByLabelText('First Name')).toHaveValue('John')
        })
    })

    // 测试 3：用户交互
    it('calls API on form submit', async () => {
        hoisted.useAuthMe.mockReturnValue({ data: mockUser, isLoading: false })
        hoisted.apiFetch.mockResolvedValue(mockUser)  // API 调用成功
        renderWithProviders()

        // 模拟用户操作
        const input = screen.getByLabelText('First Name')
        await userEvent.clear(input)          // 清空输入框
        await userEvent.type(input, 'Jane')   // 输入新名字

        // 点击保存
        const saveButton = await screen.findByRole('button', { name: /save/i })
        await userEvent.click(saveButton)

        // 验证 API 被正确调用
        await waitFor(() => {
            expect(hoisted.apiFetch).toHaveBeenCalledWith('/auth/me', {
                method: 'PATCH',
                body: JSON.stringify({ firstName: 'Jane', lastName: 'Smith' }),
            })
        })
    })
})
```

### 12.5 查询元素的方式

```tsx
// React Testing Library 鼓励"像用户一样查找元素"

// ✅ 推荐：通过可访问性属性查找
screen.getByRole('button', { name: /save/i })    // 找按钮（by role）
screen.getByLabelText('First Name')               // 找关联了 label 的 input
screen.getByText('Acme Property')                  // 找包含文本的元素

// ❌ 不推荐：通过实现细节查找
screen.getByTestId('save-button')                  // 依赖 data-testid
screen.getByClassName('btn-primary')               // 依赖 CSS 类名

// get vs query vs find：
screen.getByText('Hello')     // 找到返回元素，找不到抛错误
screen.queryByText('Hello')   // 找到返回元素，找不到返回 null（不报错）
screen.findByText('Hello')    // 异步等待元素出现（返回 Promise）
```

### 12.6 后端测试（Jest）

```ts
// 文件命名：*.spec.ts（后端用 Jest）
// apps/api/src/audit/audit-log.schema.spec.ts（LQ-141 中写的）

describe('auditLogSchema', () => {
    it('accepts a valid audit log', () => {
        const r = auditLogSchema.safeParse(validLog)
        expect(r.success).toBe(true)
    })

    it('rejects invalid uuid for id', () => {
        const r = auditLogSchema.safeParse({ ...validLog, id: 'not-a-uuid' })
        expect(r.success).toBe(false)
    })

    it('defaults details to empty object', () => {
        const { details: _details, ...rest } = validLog
        const r = auditLogSchema.parse(rest)
        expect(r.details).toEqual({})
    })

    it('coerces createdAt string to Date', () => {
        const r = auditLogSchema.parse(validLog)
        expect(r.createdAt).toBeInstanceOf(Date)
    })
})
```

### 12.7 测试覆盖率要求

```
规则：delta 80% coverage on changed files
意思：你改了的文件，新增/修改的代码行至少 80% 被测试覆盖

例如：ProfileForm.tsx 改了 100 行代码
     → 至少 80 行要被某个测试执行到

注意：
- 只看你改的文件，不看整个项目
- 不需要补旧代码的测试
- 只在 PR 中检查
```

---

## 13. Git 工作流

### 13.1 分支策略

```
main (主分支)
 ├── feature/LQ-26-auth-context          ← 你的 LQ-26 分支（已取消）
 ├── feature/LQ-141-audit-log-schema     ← 你的 LQ-141 分支
 └── feature/LQ-settings-profile-api     ← 你的 LQ-105 分支

规则：
1. 永远从最新的 main 创建新分支
2. 不要从其他 feature 分支创建（会带入别人未合并的代码）
3. PR 合并到 main
```

### 13.2 常用命令

```bash
# 拉取最新代码
git fetch origin
git checkout main
git pull origin main

# 创建新分支
git checkout -b feature/LQ-xxx-description

# 查看状态
git status         # 哪些文件被修改了
git diff           # 具体改了什么

# 提交
git add file1.ts file2.ts   # 暂存特定文件（不要用 git add .）
git commit -m "feat(portal): LQ-xxx description"

# 推送
git push -u origin feature/LQ-xxx-description   # 首次推送（-u 设置追踪）
git push                                         # 后续推送

# 合并 main 到你的分支（解决冲突用）
git fetch origin main
git merge origin/main
# 如果有冲突 → 解决 → git add → git commit
```

### 13.3 Commit Message 规范

```
格式：type(scope): LQ-xxx description

type:
  feat     — 新功能
  fix      — 修复 bug
  chore    — 杂项（配置、依赖更新）
  refactor — 重构（不改功能）
  docs     — 文档

scope:
  portal   — Portal 前端
  api      — 后端
  shared   — 共享包
  root     — 根目录

例子：
feat(portal): LQ-105 user profile & settings API integration
fix(api): LQ-141 remove duplicate audit_logs migration
chore(shared): LQ-141 add audit log Zod schemas
```

### 13.4 Merge Conflict（合并冲突）

```
冲突发生在：两个人改了同一个文件的同一部分

LQ-105 中遇到的例子：
- 你修改了 profile.tsx（加了 Notifications tab）
- 别人删除了 profile.tsx（改用 layout.tsx 嵌套路由）
- Git 不知道该听谁的 → 冲突！

解决步骤：
1. git merge origin/main         ← 尝试合并
2. 看冲突提示（哪个文件冲突了）
3. 理解别人做了什么改动
4. 决定保留什么、删除什么
5. git add 解决后的文件
6. git commit
```

---

## 14. CI/CD 流水线

### 什么是 CI/CD？

```
CI = Continuous Integration（持续集成）
    每次你推代码，自动检查代码质量

CD = Continuous Deployment（持续部署）
    检查通过后，自动部署到服务器
```

### 14.1 LandIQ 的 CI 检查项

```
你推代码到 GitHub → GitHub Actions 自动执行：

1. PR Title Check
   检查 commit message 格式是否符合 Conventional Commits
   例如：feat(portal): LQ-105 description ✅
         update settings page ❌（缺少 type 和 scope）

2. Lint（代码风格检查）
   - ESLint：检查代码逻辑问题（未使用的变量、缺少类型等）
   - Prettier：检查代码格式（缩进、分号、换行等）

3. Type Check（类型检查）
   - tsc --noEmit：检查 TypeScript 类型是否正确
   - 不生成文件，只检查

4. Test（运行测试）
   - 前端：Vitest
   - 后端：Jest
   - 检查 delta 80% 覆盖率

5. Build（编译构建）
   - 确保代码能正常编译成可部署的版本

6. Migration Smoke Test（数据库迁移测试）
   - 在测试数据库上跑 migration up → down → up
   - 确保迁移可以正常执行和回滚

7. Claude PR Review（AI 代码审查）
   - Claude 自动审查代码质量
   - 可以在 PR 评论区 @claude 触发
```

### 14.2 CI 失败怎么办？

```
LQ-141 中遇到的各种 CI 失败：

问题 1：Prettier 格式不对
  → 运行 pnpm prettier --write <文件>

问题 2：ESLint 报 "unused variable"
  → const { details, ...rest } = validLog
    改成 const { details: _details, ...rest } = validLog

问题 3：pre-existing test failures（不是你的代码导致的）
  → 在 PR 评论中说明是已有问题
  → 提供 git blame 证据

问题 4：Migration "relation already exists"
  → 检查是不是有重复的 migration
  → 删掉重复的文件

问题 5：GitHub Actions 计费问题
  → 找组长解决（现在已切换到 self-hosted runner）
```

### 14.3 Self-Hosted Runner

```
之前：CI 跑在 GitHub 的云服务器上（ubuntu）→ 免费额度用完了
现在：CI 跑在组长的 M4 Mac 上（self-hosted runner）

注意事项：
- 组长关机 = CI 不跑
- 晚上/周末可能没法跑 CI
- 速度比之前慢（12-20 分钟 vs 5-8 分钟）
- 需要先 Update Branch 把 main 合入，才能用新的 runner 配置
```

---

## 附录：常用文件路径速查

```
前端（Portal）：
  apps/portal/src/App.tsx                          — 路由配置
  apps/portal/src/components/layout/Sidebar.tsx    — 侧边栏
  apps/portal/src/hooks/use-auth-me.ts             — 获取当前用户 hook
  apps/portal/src/hooks/use-profile.ts             — Profile 更新 hooks
  apps/portal/src/lib/api-client.ts                — API 请求封装
  apps/portal/src/lib/utils.ts                     — cn() 工具函数
  apps/portal/src/pages/settings/ProfileForm.tsx   — 个人资料表单
  apps/portal/src/pages/settings/PasswordForm.tsx  — 修改密码表单

后端（API）：
  apps/api/src/auth/auth.controller.ts             — Auth 路由
  apps/api/src/auth/auth.service.ts                — Auth 业务逻辑
  apps/api/src/audit/entities/audit-log.entity.ts  — 审计日志 Entity

共享包：
  packages/shared/src/schemas/auth.schema.ts       — Auth 相关 Zod schemas
  packages/shared/src/schemas/audit-log.schema.ts  — 审计日志 Zod schemas
  packages/shared/src/index.ts                     — 导出入口

规则文件：
  rules/general.md                                 — 通用规则
  rules/frontend.md                                — 前端规则
  rules/backend.md                                 — 后端规则
  rules/design.md                                  — 设计规范
```
