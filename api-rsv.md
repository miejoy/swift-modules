# RSV 架构 API (DataFlow + ViewFlow + ResourceLoadable)

RSV 架构的核心框架 API：状态管理（DataFlow）、视图绑定（ViewFlow）、资源加载协议（ResourceLoadable）。

> 配套文档：`overview.md`（模块索引）、`architecture-rsv.md`（RSV 架构指南）
> 独立窗口的场景绑定和显隐见 `api-ui-routing.md` 的 WindowFlow 一节。

---

## DataFlow - 数据状态管理

**用途:** RSV 架构的 State 层，定义应用状态如何存储、变更、传递

**核心概念:**
- `Action` - 状态变更指令（枚举，遵循 `Action: Sendable` 协议）
- `Store<T>` - 状态容器（按类型、场景或页面实例管理） (`@MainActor ObservableObject`，`@dynamicMemberLookup`)
- `Reducer` - 状态变更逻辑 (`@MainActor (inout State, Action) -> Void`)

**协议继承体系:**
```
StorableState              ← 基础状态协议（Sendable，有 stateId）
└── AttachableState        ← 可挂载到父状态（associatedtype UpState: StateContainable，defaultStateId）
    └── SharableState      ← 可跨视图共享（UpState: SharableState，默认 AppState）
        └── FullSharableState ← 完整共享状态（+ ReducerLoadableState + ActionBindable）
InitializableState         ← 可无参初始化（init()）
StateContainable           ← 可容纳子状态（addSubStore/getSubStore/subStateIds）
ReducerLoadableState       ← 自动加载 Reducer（普通状态在 didBoxed，@ViewState 在挂载时加载）
ActionBindable             ← 可绑定默认 Action（associatedtype BindAction: Action）

通配类型（不可实例化 enum，与 Never 对称）：
Never   ← Swift 标准库，用作 UpState 终点（如 AppState.UpState = Never）
AnyState ← 用作 SubState/UpState 通配语义
```

**关键说明:**
- `FullSharableState = SharableState + ReducerLoadableState + ActionBindable`，定义 `typealias BindAction` 和 `static func loadReducers(on:)` 后，框架自动注册 reducer
- 普通 `SharableState` 的 `Store<T>.shared` — 应用级 Store，按 `ObjectIdentifier(State.self)` 缓存在 `s_mapSharedStore`，首次创建时自动 `attachToUpStore` 挂载到父状态
- **subStore API**（`State: StateContainable`）：`addSubStore(subStore)` 挂载子 Store（自动注册销毁回调），`getSubStore(of:stateId:)` 获取子 Store，`subStateIds` 查看所有子 Store ID。子 Store 销毁时自动从字典移除，无需手动 remove

**基础使用**

```swift
enum AuthAction: Action {
    case loginSucceeded
    case signedOut
}

struct AuthState: FullSharableState {
    typealias UpState = AppState
    typealias BindAction = AuthAction
    var isLoggedIn = false

    @MainActor
    static func loadReducers(on store: Store<Self>) {
        store.registerDefault { state, action in
            switch action {
            case .loginSucceeded: state.isLoggedIn = true
            case .signedOut: state.isLoggedIn = false
            }
        }
    }
}
```

**Action 三种调用方式:**

| 方法 | 场景 | 线程要求 | 示例 |
|------|------|---------|------|
| `send` | 用户直接操作（按钮点击等） | 必须主线程 | `$authState.send(action: .signedOut)` |
| `apply` | Reducer 中调用其他 Store | 必须主线程 | `Store<OtherState>.shared.apply(action: .xxx)` |
| `dispatch` | 异步回调/后台任务完成后通知 | **不限线程**（内部自动切主线程） | `Store<AuthState>.shared.dispatch(action: .loginSucceeded)` |

Reducer 不持有跨越 `await` 的 `inout state`。通过项目的 Ability 或已有 Resource 完成异步操作后，将结果 Action 发回正确的业务 Store。业务状态不操作窗口或触发展示。

> **`observe` 注意事项：**
> - 纯回调版 `observe(store:callback:)` 中，若 `callback` 捕获了 `self`，必须使用 `[weak self]` 避免循环引用（持有链：`store → observers → callback → self`）。
> - 带 Action 版 `observe(store:callback:) -> A?` 内部已用 `[weak self]`，无需额外处理。
> - B 释放后会自动清理 A 的观察记录（`mapCancellable`），无需手动 `unobserve`。
> - 仍支持手动调用 `unobserve(store:)` / `unobserveAll(store:)` 提前取消观察。

> **`addDestroyCallback` 注意：** 可多次调用，所有回调在 Store deinit 时依次执行（替代旧的 `setDestroyCallback`，支持多回调）。

> **Store 防重入设计**　同一 Store 正在 reduce 时再次同步触发的 Action 会排队，当前处理完成后继续执行。`dispatch` 另起主 actor 任务，不能在调用后立即断言结果已经写入。

> **Store 直接赋值：** `store.state = newValue` 和 `store.field = newValue` 都属于直接写入。开启 `StoreMonitor.shared.useStrictMode` 后须改用 Action，表单绑定也要走转换为 Action 的重载。

**平台:** iOS 16+, macOS 13+, tvOS 16+, watchOS 9+

**依赖:** module-monitor

---

## ViewFlow - 视图数据绑定

**用途:** SwiftUI 视图与 DataFlow 的连接层，提供响应式绑定

**核心 PropertyWrapper:**
- `@SharedState` - 跨视图共享状态订阅（`State: SharableState`，内部用 `@ObservedObject` + `SharedStoreStorage`）
- `@ViewState` - 视图私有状态（`State: StorableViewState`，内部用 `@StateObject` + `ViewStateWrapperStorage`）

**视图状态协议体系:**
```
StorableState
└── AttachableState (UpState: StateContainable)
    └── StorableViewState (UpState == SceneState)   ← @ViewState 要求的协议
        └── FullStorableViewState                   ← + ReducerLoadableState + ActionBindable

StorableState
└── AttachableState
    └── SharableState (UpState: SharableState)      ← @SharedState 要求的协议
        └── FullSharableState                        ← + ReducerLoadableState + ActionBindable
```

**刷新机制:**
两个包装器内部都有一个 `@Published var refreshTrigger: Bool = false`。Store 状态变化时通过 `addObserver` 回调 toggle `refreshTrigger`，触发 `ObservableObject.objectWillChange` → SwiftUI 视图刷新。

**`@SharedState` 细节:**
- 普通 `SharableState` → `Store.shared`（全局单例）
- `SceneSharableState` → `Store.shared(on: sceneId)`（场景级，通过 `SceneSharedStoreContainer` 缓存）
- `projectedValue` 返回 `Store<State>`，所以 `$authState.send(action:)` 拿到的是 Store

**`@ViewState` 细节:**
- `Store.box(state)` 创建临时 Store（非共享，生命周期由 SwiftUI `@StateObject` 管理）
- `configIfNeed` 绑定 sceneId/viewPath，触发 `State.didAddStoreToView(store)` → 自动 `loadReducers`
- 若 `recordViewState` 开启，注册到 `SceneState` 的 `ViewStateContainer`，支持生命周期追踪

### 页面初始化和表单绑定

每个有独立交互逻辑的页面持有自己的值类型 `@ViewState`。无入参时可直接写 `@ViewState private var viewState = EditViewState(name: "")`。有初始参数时初始化包装器，不能依赖 `onAppear` 反复重置输入。

```swift
struct EditViewState: StorableViewState {
    var name: String
    var showDetails = false
}

struct EditPage: View {
    @ViewState private var viewState: EditViewState

    init(name: String) {
        _viewState = ViewState(wrappedValue: EditViewState(name: name))
    }

    var body: some View {
        TextField("", text: $viewState.binding(of: \.name))
    }
}
```

- `$viewState` 是 Store。为可写的 `Equatable` 字段显式使用 `binding(of:)`，例如 `$viewState.binding(of: \.showDetails)`。它跳过相同值，通过 `safeUpdating` 写入并延后视图刷新通知。
- 需要联动、校验或启用了严格模式时，使用将值转换为 Action 的 `binding(of:_:)`；为默认 Action 使用 `bindingDefault(of:_:)`。配套的 `FullStorableViewState`、`BindAction` 和 `loadReducers` 示例见 `architecture-rsv.md` §2.4。
- 全局和场景共享状态都用 `@SharedState` 订阅。场景 Store 在 SwiftUI 首次更新时从环境选择，不能在 View 初始化中提前读取。表单草稿和本页弹窗开关不写入业务状态。

### 在同进程测试中观察已挂载页面

保持包装属性私有，页面状态类型用模块内可见性。测试 Target 通过 `@testable import` 导入应用模块，并引入 SwiftUI、Testing 和 ViewFlow。下例在 iOS 测试宿主中挂载上面的 EditPage。

```swift
@MainActor
final class PageObserver: ViewMonitorObserver {
    var initialName: String?

    func receiveViewEvent(_ event: ViewEvent) {
        if case let .addViewState(state, _, _) = event,
           let page = state as? EditViewState {
            initialName = page.name
        }
    }
}

@Test
@MainActor
func mountedPagePublishesViewState() async throws {
    let observer = PageObserver()
    let token = ViewMonitor.shared.addObserver(observer)
    defer { token.cancel() }
    let page = EditPage(name: "Sample")
        .environment(\.recordViewState, true)
        .frame(width: 320, height: 100)
    _ = ImageRenderer(content: page).uiImage
    let deadline = ContinuousClock.now + .seconds(2)
    while observer.initialName == nil && ContinuousClock.now < deadline {
        try await Task.sleep(for: .milliseconds(10))
    }
    #expect(observer.initialName == "Sample")
}
```

- `recordViewState` 默认关闭。首次挂载前只在目标测试子树开启。观察者为弱引用，测试期间需保留 observer 和 token。仅构造 View 或单独 `Store.box` 不会触发挂载事件。等待目标事件时设失败上限，避免依赖固定的调度次数。
- 按状态类型过滤 `.addViewState`、`.updateViewState`、`.removeViewState`，多实例还需核对场景、`viewPath` 和 `stateId`。用隔离样例，禁止全局记录、打印或导出密码、手势轨迹、聊天内容等敏感数据。
- XCUITest 在独立进程，通过可访问性标识和可见行为断言。该观察方法不能跨进程读取 App，也不能代替页面停留测试。

**平台:** iOS 16+, macOS 13+, tvOS 16+, watchOS 9+

**依赖:** data-flow, module-monitor

---

### RoutableView 协议体系（路由导航核心）

ViewFlow 提供了一套完整的 View 协议体系，用于支持路由导航、参数传递和视图追踪：

#### 协议继承关系
```swift
// 基础协议
protocol TrackableView: View {
    associatedtype Content: View
    @ViewBuilder @MainActor var content: Self.Content { get }
    var trackId: String { get }  // 默认 = 类名
}

// 初始化参数协议
protocol InitializableView: View {
    associatedtype InitData: Sendable
    @MainActor init(_ data: InitData)
    static func makeInitializeData(from: Any) -> InitData?  // 默认返回 nil
}

protocol VoidInitializableView: InitializableView where InitData == Void {
    @MainActor init()  // 无参初始化
}

// 核心 RoutableView（通用路由基础，提供 defaultRoute 和 RouteWrapperView）
protocol RoutableView: TrackableView, InitializableView { }
protocol VoidRoutableView: RoutableView, VoidInitializableView { }

// PushableView（导航栈压入，定义在 navigation-flow，非 view-flow）
protocol PushableView: RoutableView, Sendable { }
protocol VoidPushableView: PushableView, VoidInitializableView { }

// PresentableView（模态展示，定义在 present-flow，非 view-flow）
protocol PresentableView: RoutableView { }
protocol VoidPresentableView: PresentableView, VoidInitializableView { }
```

#### 协议选择原则

**核心判断：该视图是否需要被 push（导航栈压入）或 present（模态弹出）打开？**

| 调用方式 | 使用协议 |
|---------|--------|
| 通过 `NavigationLink` / `navStack.push()` 打开，**无参数** | `VoidPushableView` |
| 通过 `NavigationLink` / `navStack.push()` 打开，**有参数** | `PushableView` |
| 通过已注册路由 `presentManager.present()` / `presentManager.presentFullCover()` 打开，**无参数** | `VoidPresentableView` |
| 通过已注册路由 `presentManager.present()` / `presentManager.presentFullCover()` 打开，**有参数** | `PresentableView` |
| WindowFlow 独立窗口的根视图 | `VoidInitializableView`，与 `WindowWithViewOperableState.WindowView` 关联 |
| 状态驱动直接内嵌（`Group`/`if`/`switch`），**不被 push/present** | `VoidRoutableView` 或普通 `View` |
| 子组件（Cell、Overlay 等） | 普通 `View`，**不需要路由协议** |

> **常见误区：** 首页、根视图等通过条件分支直接显示的视图**不需要** `PushableView` 或 `PresentableView`，只需 `VoidRoutableView` 或普通 `View`。只有真正被 push/present 打开的视图才继承对应协议。

#### 使用示例

**1. 无参数、状态驱动显示（VoidRoutableView）**
```swift
// 首页等直接显示的根视图，不需要 push/present
struct HomeView: VoidRoutableView {
    var content: some View {
        VStack {
            Text("Home")
        }
    }
}
// internal 类型无需显式实现 init()，编译器可合成无参初始化方法（所有存储属性均有默认值时）
// public 类型需显式声明 public init() {}
```

**2. 无参数、通过 present 弹出（VoidPresentableView）**
```swift
struct SettingsView: VoidPresentableView {
    var content: some View { Text("Settings") }
}
// 注册路由后，用 presentManager.present() 或 presentManager.presentFullCover() 打开。
```

**3. 带参数、通过 push 打开（PushableView）**
```swift
// 参数结构体必须遵循 Sendable
struct DetailParam: Sendable {
    let itemId: String
    let title: String
}

struct DetailView: PushableView {
    let itemId: String
    let title: String
    
    init(_ param: DetailParam) {
        self.itemId = param.itemId
        self.title = param.title
    }
    
    var content: some View {
        VStack {
            Text(title)
            Text("ID: \(itemId)")
        }
    }
}
```

**4. 绑定参数 View（支持 @Binding）**
```swift
struct EditParam: Sendable {
    @Binding var value: String
}

struct EditView: PushableView {
    @Binding var value: String
    
    init(_ param: EditParam) {
        self._value = param.$value
    }
    
    var content: some View {
        TextField("Edit", text: $value)
    }
}
```

#### 视图注册方式

**方式 1：Modifier 注册（推荐，在 onAppear 自动触发）**
```swift
@main
struct MyApp: App {
    var body: some Scene {
        WindowGroup {
            MainView()
                // 注册 PushableView（使用默认路由）
                .registerPushOn { navManager in
                    navManager.registerDefaultPushableView(DetailView.self)
                }
                // 注册 PresentableView
                .registerPresentOn { presentCenter in
                    presentCenter.registerDefaultPresentableView(LoginView.self)
                    presentCenter.registerDefaultPresentableView(SettingsView.self)
                }
        }
    }
}
```

**方式 2：在应用启动入口注册全局路由**

```swift
NavigationCenter.shared.registerPushableView(DetailView.self, for: .init("custom_route"))
PresentCenter.shared.registerDefaultPresentableView(LoginView.self)
```

按作用域选一种方式，每个路由只注册一次。场景注册使用方式 1 的回调参数。默认注册和调用使用同一类型的 `defaultRoute`，自定义注册和调用使用同一个命名路由。

#### 视图存储位置规范

参考 DemoApp 的目录组织（项目地址见 `SKILL.md`）：

```
DemoApp/Views/
├── MainView.swift              # 主界面（根视图）
├── ViewCenter.swift            # 路由注册中心
│
├── Navigation/                 # 导航功能模块
│   ├── NavigationRootView.swift    # 模块主视图（VoidRoutableView）
│   ├── PushFirstView.swift         # 可推入视图（PushableView）
│   ├── PushSecondView.swift        # 可推入视图（带参数）
│   └── ...
│
├── Present/                    # 模态呈现模块
│   ├── PresentRootView.swift       # 模块主视图
│   ├── PresentFirstView.swift      # 可呈现视图（PresentableView）
│   └── ...
│
├── Alert/                      # 弹窗模块
│   ├── AlertRootView.swift         # 模块主视图
│   └── SecondAlertView.swift       # 子弹窗视图
│
├── Keychain/                   # Keychain 功能模块
│   └── KeychainRootView.swift      # 模块主视图
│
└── Notification/
    ├── NotificationRootView.swift
    ├── NotificationDetailView.swift
    └── NotificationDetailViewState.swift  # 页面私有状态
```

**规则：**
- **按功能模块分目录**：每个功能模块一个目录（如 `Navigation/`、`Present/`、`Alert/`），模块内主视图命名为 `XxxRootView`
- **可路由视图**：直接放在模块目录内，根据调用方式选择协议（push → `PushableView`，present → `PresentableView`，直接显示 → `VoidRoutableView` 或 `View`）
- **子视图**：直接放在模块目录内，**不遵循路由协议**，就是普通 `View`
- **状态归属**　业务 SharedState 和业务 Manager 放 `States/`。页面 ViewState 和窗口等界面共享状态与对应 View 放在 `Views/` 下

#### 注册检重机制

框架自动防止重复注册：
```swift
// 同一路由只能注册一次，重复注册会 fatalError
let route = ViewRoute<DetailParam>("DetailView")
navManager.registerPushableView(DetailView.self, for: route)
navManager.registerPushableView(DetailView.self, for: route)  // ❌ Fatal error!
```

#### 可返回结果的路由（ResultableRouteData）

界面在关闭时把结果返回给调用方，调用方用 `async throws` 等待。适用于选择器、确认弹窗、编辑页等「打开界面 → 拿到用户输入 → 继续流程」的场景。

**核心类型（`ViewFlow/Base/ResultableRouteData.swift`、`ViewFlow/View/ResultableView.swift`）：**

| 类型 | 说明 |
|------|------|
| `ResultableRouteData<InitData, ResultData>` | 路由数据，携带 `initData` 与结果回调句柄；提供 `finishRoute(_:)` / `cancelRoute()` / `failRoute(reason:)` |
| `ResultViewRoute<InitData, ResultData>` | `ViewRoute<ResultableRouteData<InitData, ResultData>>` 的 typealias |
| `ResultableView` | 界面协议，`InitData == ResultableRouteData<InitParam, ResultData>` |
| `VoidResultableView` | `ResultableView where InitParam == Void` |
| `ViewResult<ResultData>` | `.finished(data)` / `.cancelled` / `.failed(reason:)`；`get()` 抛错、`resultToResultData()` 转 `Result` |
| `ViewRouteError` | `.cancelled` / `.failed(reason:)` |
| `CancellableRouteData` | 路由管理方用来 cancel/fail 的协议，`ResultableRouteData` 已实现 |

**1. 定义可返回结果的界面**

```swift
struct Item: Identifiable, Sendable {
    let id: Int
    let name: String
}

struct ItemPickerViewState: StorableViewState {
    var selected: [Item] = []
}

struct ItemPickerView: PushableView, ResultableView {
    typealias InitParam = [Item]
    typealias ResultData = [Item]

    @Environment(\.dismiss) var dismiss
    @ViewState private var viewState = ItemPickerViewState()

    let routeData: ResultableRouteData<[Item], [Item]>

    init(_ routeData: ResultableRouteData<[Item], [Item]>) {
        self.routeData = routeData
    }

    var content: some View {
        List(routeData.initData) { item in
            Button {
                if let index = viewState.selected.firstIndex(where: { $0.id == item.id }) {
                    $viewState.selected.remove(at: index)
                } else {
                    $viewState.selected.append(item)
                }
            } label: {
                HStack {
                    Text(verbatim: item.name)
                    if viewState.selected.contains(where: { $0.id == item.id }) {
                        Image(systemName: "checkmark")
                    }
                }
            }
        }
        .toolbar {
            Button("完成") {
                routeData.finishRoute(viewState.selected)   // 1. 先返回结果
                dismiss()                         // 2. 再关闭界面
            }
        }
    }
}

// 无参数版本用 VoidResultableView
struct ConfirmView: PresentableView, VoidResultableView {
    typealias ResultData = Bool
    // InitParam == Void，routeData 类型为 ResultableRouteData<Void, Bool>
    let routeData: ResultableRouteData<Void, Bool>
    init(_ routeData: ResultableRouteData<Void, Bool>) { self.routeData = routeData }
    @Environment(\.presentManager) private var presentManager

    var content: some View {
        Button("确认") {
            routeData.finishRoute(true)
            presentManager.dismissTopView()
        }
    }
}
```

**2. 注册（和普通路由完全一致）**

```swift
// PushableView
navManager.registerDefaultPushableView(ItemPickerView.self)
// PresentableView
presentCenter.registerDefaultPresentableView(ConfirmView.self)
```

**3. 调用方等待结果（async throws）**

```swift
struct PickerEntry: View {
    @Environment(\.navStack) private var navStack
    @Environment(\.presentManager) private var presentManager
    let items: [Item]
    let onConfirm: ([Item]) -> Void
    let onFailure: (Error) -> Void

    var body: some View {
        Button("选择") {
            guard let navStack else { return }
            Task {
                do {
                    let picked = try await navStack.push(ItemPickerView.defaultRoute, items)
                    let ok = try await presentManager.present(ConfirmView.defaultRoute)
                    if ok { onConfirm(picked) }
                } catch ViewRouteError.cancelled {
                    return
                } catch {
                    onFailure(error)
                }
            }
        }
        .disabled(navStack == nil)
    }
}
```

`navStack` 来自最近的导航栈，未挂载时为 nil。若栈内已有按默认路由打开的 DetailView，解包后可指定起点 `try await navStack.push(ItemPickerView.defaultRoute, items, baseOn: DetailView.defaultRoute.eraseToAnyRoute())`。在支持全屏的系统上，可将确认操作改为 `try await presentManager.presentFullCover(ConfirmView.defaultRoute)`。

**关键约定：**

- **回调有且仅有一次**：`ResultHandle` 用 `DispatchQueue.syncOnStoreQueue` 取出即置空，`finishRoute` 之后再 `cancelRoute` 是 no-op，连续两次 `finishRoute` 也只回调一次
- **deinit 兜底**：路由管理方漏调 cancel/fail 时，`ResultHandle.deinit` 会回调 `.cancelled`，防止调用方永久挂起
- 先交付结果，再按入口关闭。上例为 push 页面；用 PresentFlow 登记的业务全屏路由通过 `presentManager.dismissTopView()` 关闭
- **`ResultData == Void`** 时有便利方法 `finishRoute()`（无参）
- 普通 `ViewRouteData` 可调 `cancelRouteIfNeeded()` / `failRouteIfNeeded(reason:)`，对非 `CancellableRouteData` 是 no-op

**路由管理方自动触发 cancel/fail 的场景：**

| 场景 | 结果 |
|------|------|
| `navStack.pop()` / `popToRoot()` / `remove(with:)` | `.cancelled` |
| `navStack.push(_, baseOn:)` 清除上方 page | 被清除的 page → `.cancelled` |
| `presentManager.dismissTopView()` / `dismissViewOnLevel()` / `dismissToRootView()` | `.cancelled` |
| 用户侧滑返回 / 下拉关闭 sheet | `.cancelled` |
| 路由未注册 | `.failed(reason:)` |
| `baseOn` 指定的路由不在栈中 | `.failed(reason:)` |
| initData 类型与注册的界面不匹配 | `.failed(reason:)` |

**平台:** iOS 16+, macOS 13+, tvOS 16+, watchOS 9+

---

## ResourceLoadable - 可加载资源协议

**用途:** 定义可加载资源的统一协议，RSV 架构中 Resource 层的基础协议

> **设计指南见 `architecture-resource.md`** — 什么该定义成资源、Category/Loader 多对一拆分、actor 单例写法、mock 测试与实现替换。本节只列 API。

适用于用一组输入和一种响应表示的加载路径。项目采用多操作 Ability 时保留带类型的方法，不为套用 Resource 强行合并请求和响应。

**核心协议:** `LoadableResource`（注意：协议名是 `LoadableResource`，模块名为 `ResourceLoadable`）

```swift
public protocol LoadableResource {
    static var category: ResourceCategory { get }     // 资源类别，匹配 ResourceLoader
    associatedtype ExtraData                            // 传入额外数据（Void 时有无参便利方法）
    associatedtype Response: Sendable                   // 返回数据类型

    func open(with extraData: ExtraData) async throws -> AsyncStream<Response>
}
```

**核心 API:**

| API | 说明 |
|-----|------|
| `ResourceCategory` | 资源类别 enum（`.unknown` / `.file` / `.web` / `.custom(String)`），用于匹配 `ResourceLoader` |
| `ResourceCenter.shared` | 资源调度中心，单例 |
| `ResourceCenter.registerLoader(_:)` | 注册加载器，把 `Loader.categories` 全部指向它；重复注册**覆盖**并记 `duplicateRegistration` 事件 |
| `ResourceLoader` | 资源加载器协议（`AnyObject, Sendable`），`static var categories: Set<ResourceCategory>` + `load(_:with:)` |
| `ResourceMonitor` | 资源事件监控（`addResourceLoader` / `noLoaderFoundForResource` / `duplicateRegistration` / `fatalError`） |
| `resource.open(with:)` | 打开资源，返回 `AsyncStream<Response>` **持续推送** |
| `resource.openOnce(with:)` | 打开资源**只取第一个值** |
| `resource.open()` / `resource.openOnce()` | `ExtraData == Void` 时的无参便利方法 |
| `LoadResourceError` | `.noLoaderForResource(ResourceCategory)` / `.noValueReceiveWhenCompletion` / `.resourceTypeError` |

**Category 定义方式：** `ResourceCategory` 是 enum，业务侧统一用 `.custom(String)` 扩展静态常量。业务类放 `Constants.swift`，功能性类放对应 Ability 文件：

```swift
// Constants.swift — 业务 ResourceCategory（与 ViewRoute 并列）
extension ResourceCategory {
    static let userProfile = ResourceCategory.custom("user.profile")
}

// LocationAbility.swift — 功能性 ResourceCategory（内聚在 Ability 内）
extension ResourceCategory {
    static let locationPermission = ResourceCategory.custom("location.permission")
    static let locationUpdates    = ResourceCategory.custom("location.updates")
}
```

**使用示例:**
```swift
// 1. 定义资源（open 用框架默认实现，无需自己写）
struct UserProfileResource: LoadableResource {
    static var category: ResourceCategory { .userProfile }
    typealias ExtraData = String        // userId
    typealias Response = UserProfile
}

// 2. 实现 Loader（一个 Loader 可处理多个 Category，优先 actor + 单例）
actor LocationLoader: ResourceLoader {
    static let categories: Set<ResourceCategory> = [.locationPermission, .locationUpdates]
    static let shared = LocationLoader()
    private let manager = CLLocationManager()   // 多个 Category 共用内部状态
    private init() {}

    func load<Resource: LoadableResource>(
        _ resource: Resource,
        with extraData: Resource.ExtraData
    ) async throws -> AsyncStream<Resource.Response> {
        switch Resource.category {
        case .locationPermission: return try await requestPermission()
        case .locationUpdates:    return try await startUpdates(with: extraData)
        default: throw LoadResourceError.resourceTypeError
        }
    }
}

// 3. 启动时注册
ResourceCenter.shared.registerLoader(LocationLoader.shared)

// 4. 调用
let profile = try await UserProfileResource().openOnce(with: "user_123")

for await coord in try await LocationUpdatesResource().open(with: .best) {
    Store<LocationState>.shared.dispatch(action: .locationUpdated(coord))
}
```

**关键约定:**
- `ResourceCategory` 是**数据切面**，粒度细，一个 App 几十上百个正常；`ResourceLoader` 是**实现载体**，粒度粗，可处理多个 Category
- 同一功能的不同数据获取拆成不同 Category（如定位权限 / 位置监听），但可共用一个 Loader
- Loader 一般单例，**优先 `actor`**（内部有可变状态时自动保证并发安全）
- 重复注册会覆盖 —— **正常运行时** `duplicateRegistration` 是告警（两个 Loader 抢同一资源）；**单元测试**可有意覆盖为 mock Loader，注意进程内共享的注册表，避免污染其他用例

**依赖:** module-monitor

**平台:** iOS 15+, macOS 12+, tvOS 15+, watchOS 8+
