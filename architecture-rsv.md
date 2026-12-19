# RSV 架构实现指南

RSV (Resource-State-View) 架构模式的应用实现方案，展示如何使用 swift-modules 框架构建完整业务应用。

> 绑定与同进程观察见 `api-rsv.md`，独立窗口和场景绑定见 `api-ui-routing.md`。

## RSV 架构核心概念

**Resource-State-View** 是 MieJoy 框架推荐的架构模式：

- **Resource** 声明外部数据的加载方式。本篇的加载示例使用 `LoadableResource`，详见 `architecture-resource.md`。项目已选用 Ability 时按有类型的方法接入多操作依赖，不强行合并成一组 `ExtraData` / `Response`。
- **State** 管理业务数据、规则、操作和结果，不依赖具体页面、场景生命周期或窗口，也不直连 Service / SDK。
- **View** 通过 `@SharedState` 订阅所需状态，按作用域区分共享展示与页面私有交互，见 2.3。

### 数据流

```
User Interaction
    ↓ send Action
View ──→ Reducer ──→ State 更新 ──→ View 自动刷新
    ↑                    │
    └────────────────────┘
        @SharedState / @ViewState 订阅

异步操作：
Reducer ──→ 异步任务 ──→ dispatch Action ──→ State 更新

Resource 加载：
Resource.open() ──→ ResourceCenter 路由 ──→ ResourceLoader 加载 ──→ AsyncStream<Response>
```

### 三层职责

| 层 | 职责 | 框架支持 |
|------|------|---------|
| **View** | UI 渲染、用户交互 → 发送 Action | `@SharedState` / `@ViewState` / ViewFlow |
| **State** | 状态结构定义、Reducer 处理逻辑；按项目方案通过 Ability 或 Resource 访问外部数据 | DataFlow (`Store` / `Action` / `Reducer`) |
| **Resource** | 声明式加载非内存数据（文件/网络/定位/权限/设备信息…） | `LoadableResource` / `ResourceCenter` / `ResourceLoader` |

---

## 一、State 定义模式

### 1.1 AppState - 全局根状态

框架已内置 `AppState`，定义在 DataFlow 中，作为所有子 State 的根：

```swift
// 框架内置定义（无需自己实现）
public struct AppState: StateContainable, SharableState {
    public typealias UpState = Never
    public init() {}
}
```

子 State 通过 `typealias UpState = AppState` 声明归属关系，DataFlow 框架自动管理层级。

### 1.2 SharedState - 跨视图共享状态

应用级共享状态可挂载到 `AppState`，场景级状态归相应 `SceneState`。以下是使用 Resource 的应用级认证示例。

```swift
// States/Auth/AuthState.swift

enum AuthAction: Action {
    case login(String, String)       // 用户名, 密码
    case loginSuccess
    case loginFailed(AuthError)      // Error 需为 Sendable 类型
    case logout
}

struct AuthState: FullSharableState {
    typealias UpState = AppState
    typealias BindAction = AuthAction
    
    var isLoggedIn: Bool = false
    var isLoggingIn: Bool = false
    var loginError: AuthError?
    
    static func loadReducers(on store: Store<AuthState>) {
        store.registerDefault { state, action in
            switch action {
            case .login(let username, let password):
                state.isLoggingIn = true
                state.loginError = nil
                // 异步任务完成后 dispatch 结果
                // 本例通过 LoginResource 登录
                Task {
                    do {
                        _ = try await LoginResource().openOnce(with: .init(username, password))
                        Store<AuthState>.shared.dispatch(action: .loginSuccess)
                    } catch {
                        Store<AuthState>.shared.dispatch(action: .loginFailed(.networkError))
                    }
                }
                
            case .loginSuccess:
                state.isLoggedIn = true
                state.isLoggingIn = false
                
            case .loginFailed(let error):
                state.isLoggingIn = false
                state.loginError = error
                
            case .logout:
                state.isLoggedIn = false
            }
        }
    }
}
```

> **注意**：`Action` 协议要求 `Sendable`，`case` 中的关联值类型也必须满足 `Sendable`。`Error` 协议本身不满足 `Sendable`，需用具体的 `enum` Error 类型并标记 `Sendable`。

### 1.3 多个子 State 的组织

每个功能模块定义独立的 State，通过 `UpState` 挂载到 `AppState`：

```swift
// States/Settings/SettingsState.swift
enum SettingsAction: Action {
    case toggleDarkMode
    case changeLanguage(String)
}

struct SettingsState: FullSharableState {
    typealias UpState = AppState
    typealias BindAction = SettingsAction
    
    var isDarkMode: Bool = false
    var language: String = "zh-Hans"
    
    static func loadReducers(on store: Store<SettingsState>) {
        store.registerDefault { state, action in
            switch action {
            case .toggleDarkMode:
                state.isDarkMode.toggle()
            case .changeLanguage(let lang):
                state.language = lang
            }
        }
    }
}
```

子 State 无需手动注册——访问 `Store<AuthState>.shared` 时框架自动调用 `loadReducers` 并挂载到父层级。

### 协议继承关系

```
StorableState (Sendable)
└── AttachableState            ← 子 State 实现（需指定 UpState: StateContainable，defaultStateId）
    └── SharableState          ← 跨视图共享状态（含 InitializableState）
        └── FullSharableState  ← SharableState + ReducerLoadableState + ActionBindable

StateContainable               ← 容器标记协议，由 AppState 等实现，提供子 Store 挂载能力

通配类型（不可实例化 enum，与 Never 对称）：
Never   ← 用作 UpState 终点（如 AppState.UpState = Never）
AnyState ← 用作 SubState/UpState 通配语义

ViewFlow 中的视图状态：
StorableViewState: AttachableState (UpState == SceneState)
FullStorableViewState: StorableViewState + ReducerLoadableState + ActionBindable
```

---

## 二、View 连接 State

### 2.1 使用 @SharedState 访问状态

```swift
struct HomeView: View {
    @SharedState private var authState: AuthState
    @SharedState private var settingsState: SettingsState
    
    var body: some View {
        VStack {
            if authState.isLoggedIn {
                ContentView()
            } else {
                LoginView()
            }
        }
        .preferredColorScheme(settingsState.isDarkMode ? .dark : .light)
    }
}
```

### 2.2 发送 Action 的三种方式

```swift
// 方式 1: send - 用户操作触发的事件
$authState.send(action: .login(username, password))

// 方式 2: dispatch - 异步操作完成后发送事件
Store<AuthState>.shared.dispatch(action: .loginSuccess)

// 方式 3: apply - 同步执行另一个事件（在某个事件处理过程中需要嵌套触发时使用）
Store<SettingsState>.shared.apply(action: .toggleDarkMode)
```

- **`send`** — 用户交互产生的事件，如点击按钮、输入文本等，从 View 层发出
- **`dispatch`** — 异步任务（网络请求、定时器等）完成后将结果以 Action 形式发送回 Store
- **`apply`** — 在 Reducer 处理某个 Action 的过程中，需要同步触发另一个 Action 时使用

### 2.3 按职责区分三类状态

先判断数据归谁，再选择 Store。两个不同的界面可能使用同一份业务数据，但展示和编辑过程各自独立。

| 问题 | 状态与位置 | 应用锁示例 |
|---|---|---|
| 关闭所有页面后仍成立的设置、规则和结果是什么？ | `States/` 下的业务 SharedState，应用级用 `Store<S>.shared`，有业务域隔离时沿用项目的域级 Store | 启用配置、凭据校验、取消认证与验证结果 |
| 当前场景要显示什么？ | `Views/` 下与 View 同目录的界面共享状态。场景级用 `Store<S>.shared(on: sceneId)` | 接收场景事件，决定遮挡、锁屏、恢复和窗口显隐 |
| 本次打开页面有哪些私有交互？ | 各交互页自己的值类型 `@ViewState`，不放入共享 Store | 设置页的确认步骤和解锁页的错误提示各自独立 |

设置页只需订阅业务状态。解锁页同时读业务与窗口状态，业务校验成功后再通知窗口层。业务状态不反向查找窗口 Store，不决定展示哪个页面。

### 2.4 页面私有状态

表单、选择、弹窗开关、互斥面板和页面步骤都属于页面交互。简单字段用 `struct` 遵循 `StorableViewState`，需要集中处理联动动作时用 `FullStorableViewState`。下例修改筛选词时清空选中项。

```swift
struct PickerViewState: FullStorableViewState {
    enum Event: Action {
        case filterChanged(String)
        case select(Int)
    }

    typealias BindAction = Event
    var filter = ""
    var selectedID: Int?

    @MainActor
    static func loadReducers(on store: Store<Self>) {
        store.registerDefault { state, event in
            switch event {
            case .filterChanged(let value):
                state.filter = value
                state.selectedID = nil
            case .select(let id):
                state.selectedID = id
            }
        }
    }
}

struct PickerPage: View {
    @ViewState private var viewState = PickerViewState()
    let ids: [Int]

    var body: some View {
        VStack {
            TextField("", text: $viewState.bindingDefault(of: \.filter) { .filterChanged($0) })
            ForEach(ids.filter { viewState.filter.isEmpty || String($0).contains(viewState.filter) }, id: \.self) { id in
                Button {
                    $viewState.send(action: .select(id))
                } label: {
                    Text(verbatim: String(id)).bold(viewState.selectedID == id)
                }
            }
        }
    }
}
```

保留原生焦点、瞬时手势、播放器、计时器等机制。不要把整个页面拆成零散 `@State` 或用 `@State var viewState = …` 持有 `@Observable` 类。纯静态展示无需空壳状态，子组件可接收值、Binding 或动作闭包。

---

## 三、Resource 层实现（速查）

> **完整设计指南见 `architecture-resource.md`** — 资源识别判定、Category/Loader 拆分粒度、mock 测试、实现替换。这里只给最小可用骨架。

以下示例限于采用 Resource 的加载路径。按接口的输入和响应选择一次性或持续加载。

### 3.1 定义 Category

`ResourceCategory` 是 enum，业务侧统一用 `.custom(String)` 扩展。业务类放 `Constants.swift`（与 ViewRoute 并列），功能性类放对应 Ability 文件：

```swift
// Constants.swift — 业务 ResourceCategory
extension ResourceCategory {
    static let userProfile = ResourceCategory.custom("user.profile")
}

// LocationAbility.swift — 功能性 ResourceCategory（内聚在 Ability 内）
extension ResourceCategory {
    static let locationPermission = ResourceCategory.custom("location.permission")
    static let locationUpdates    = ResourceCategory.custom("location.updates")
}
```

按加载内容划分 Category，不以异步与否决定接入方式。

### 3.2 定义资源

```swift
// Resources/UserResource.swift

struct UserResource: LoadableResource {
    static var category: ResourceCategory { .userProfile }

    typealias ExtraData = String   // userId，无参用 Void
    typealias Response = User

    // open() 默认通过 ResourceCenter 路由到对应 ResourceLoader
    // 无需自己实现 open(with:)，框架提供默认扩展
}
```

### 3.3 实现 ResourceLoader（actor 单例）

**一个 Loader 可以处理多个 Category**（同功能的不同数据获取归到一起，共享内部状态）：

```swift
// Resources/LocationLoader.swift

actor LocationLoader: ResourceLoader {
    static let categories: Set<ResourceCategory> = [
        .locationPermission,
        .locationUpdates,
    ]
    static let shared = LocationLoader()

    private let manager = CLLocationManager()   // 两个 Category 共用
    private init() {}

    func load<Resource: LoadableResource>(
        _ resource: Resource,
        with extraData: Resource.ExtraData
    ) async throws -> AsyncStream<Resource.Response> {
        switch Resource.category {
        case .locationPermission:
            return try await requestPermission()
        case .locationUpdates:
            return try await startUpdates(with: extraData)
        default:
            throw LoadResourceError.resourceTypeError
        }
    }
}
```

> Loader 一般是单例，**优先用 `actor`**（内部通常有可变状态，actor 自动保证并发安全）。

### 3.4 注册并使用

```swift
// 业务 Loader 在 LaunchManager.appInit() 手动注册
ResourceCenter.shared.registerLoader(UserLoader.shared)

// 功能性 Loader 在 Ability load 方法中自动注册（如 LocationLoader）
// func load() { ResourceCenter.shared.registerLoader(LocationLoader.shared) }

// 在 Reducer 中使用 —— State 只调 Resource
case .loadUser:
    state.isLoading = true
    Task {
        do {
            let user = try await UserResource().openOnce(with: userId)
            Store<UserState>.shared.dispatch(action: .userLoaded(user))
        } catch {
            Store<UserState>.shared.dispatch(action: .loadFailed)
        }
    }

// 持续监听资源用 open()
Task {
    for await coord in try await LocationUpdatesResource().open(with: .best) {
        Store<LocationState>.shared.dispatch(action: .locationUpdated(coord))
    }
}
```

### Resource 体系核心 API

| 组件 | 职责 |
|------|------|
| `LoadableResource` | 资源声明协议，定义 `category` / `ExtraData` / `Response` |
| `ResourceCategory` | 资源类别（`.file` / `.web` / `.custom(String)`），**数据切面，粒度细** |
| `ResourceLoader` | 加载器协议，实现具体加载逻辑，**实现载体，粒度粗，可处理多个 Category** |
| `ResourceCenter` | 全局路由中心，`registerLoader` 注册、`load` 路由 |
| `open(with:)` | 持续监听，返回 `AsyncStream<Response>` |
| `openOnce(with:)` | 只取第一个值即返回 |

### 两个设计收益

1. **可测试** — 注册 mock Loader 即可模拟整个数据来源，被测 State/View 代码零改动
2. **可替换** — 同一 Category 的实现可随时换（默认网络 → 三方库 → 自研），上层零改动

---

## 四、异步操作模式

Reducer 中需要执行异步操作时的标准模式：

```swift
enum DataAction: Action {
    case loadData
    case dataLoaded([Item])
    case loadFailed(DataError)
    case saveItem(Item)
    case saveSuccess
}

struct DataState: FullSharableState {
    typealias UpState = AppState
    typealias BindAction = DataAction
    
    var items: [Item] = []
    var isLoading: Bool = false
    var error: DataError?
    
    static func loadReducers(on store: Store<DataState>) {
        store.registerDefault { state, action in
            switch action {
            case .loadData:
                state.isLoading = true
                state.error = nil
                // 发起异步任务，完成后 dispatch 结果
                // 本例使用 Resource，异步完成后发送结果
                Task {
                    do {
                        let items = try await ItemListResource().openOnce()
                        Store<DataState>.shared.dispatch(action: .dataLoaded(items))
                    } catch {
                        Store<DataState>.shared.dispatch(action: .loadFailed(.fetchFailed))
                    }
                }
                
            case .dataLoaded(let items):
                state.items = items
                state.isLoading = false
                
            case .loadFailed(let error):
                state.isLoading = false
                state.error = error
                
            case .saveItem(let item):
                Task {
                    do {
                        _ = try await ItemSaveResource().openOnce(with: item)
                        Store<DataState>.shared.dispatch(action: .saveSuccess)
                    } catch {
                        Store<DataState>.shared.dispatch(action: .loadFailed(.saveFailed))
                    }
                }
                
            case .saveSuccess:
                // 保存成功后同步触发重新加载
                Store<DataState>.shared.apply(action: .loadData)
            }
        }
    }
}
```

**要点**：
- Reducer 中只发起异步任务，不阻塞等待结果
- 通过已有 Ability 或 Resource 取数，不直连 Service / SDK / URLSession
- 异步完成后用 `dispatch` 发送结果 Action
- 需要在 Reducer 中链式触发另一个 Action 时用 `apply`
- Action 的关联值类型必须满足 `Sendable`

---

## 五、最佳实践

### 5.1 评审状态归属

按 2.3 逐项核对。场景共享并不等于业务共享。新增一个设置入口时，应能复用同一业务 Store，且无需初始化或操作展示窗口。

### 5.2 Action 设计原则

```swift
// ✅ 清晰、具体、携带数据
enum DataAction: Action {
    case loadData
    case dataLoaded([Item])       // 结果反映在 payload
    case saveItem(Item)           // 清晰的意图
    case saveFailed(DataError)    // 错误信息完整
}

// ❌ 避免含糊、无数据的 Action
enum BadAction: Action {
    case update                    // 含糊不清
    case processing                // 不携带数据
    case error                     // 信息不完整
}
```

### 5.3 异步操作原则

```swift
// ✅ Reducer 中发起异步任务，通过 Resource 取数据，完成后 dispatch 结果
case .loadData:
    state.isLoading = true
    Task {
        let result = try await ItemListResource().openOnce()
        Store<DataState>.shared.dispatch(action: .dataLoaded(result))
    }

// ❌ 不要在 Reducer 中阻塞等待
case .loadData:
    state.isLoading = true
    let data = try await ItemListResource().openOnce()  // ❌ 阻塞 Reducer
    state.isLoading = false

// ❌ 不要直连 Service / SDK / URLSession，无法 mock、无法替换实现
case .loadData:
    Task {
        let result = try await DataService.fetch()      // ❌ 依赖硬编码
    }
```

### 5.4 采用 Resource 时的加载示例

| State 需要的东西 | ❌ 错误做法 | ✅ 正确做法 |
|-----------------|-----------|-----------|
| 网络数据 | `URLSession` / `APIClient` 直连 | `XxxResource().openOnce()` |
| 定位 | `CLLocationManager` 直用 | `LocationResource().open()` |
| 权限状态 | 直接问系统 API | `XxxPermissionResource().openOnce()` |
| 设备信息 | `UIDevice.current` 直读 | `DeviceInfoResource().openOnce()` |
| 文件内容 | `FileManager` 直读 | `XxxFileResource().openOnce()` |

> 详见 `architecture-resource.md`。多操作依赖的 Ability 设计见 `ability-system.md`。

---

## 参考

- `architecture-resource.md` — **Resource 层完整设计指南**（识别判定、Category/Loader 拆分、mock 测试、实现替换）
- MieJoy DataFlow: https://github.com/miejoy/data-flow
- MieJoy ViewFlow: https://github.com/miejoy/view-flow
- MieJoy ResourceLoadable: https://github.com/miejoy/resource-loadable
