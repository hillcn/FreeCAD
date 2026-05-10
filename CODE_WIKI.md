# FreeCAD Code Wiki

## 1. 仓库概览

FreeCAD是一款开源的参数化3D建模软件，专门用于设计真实世界的物体。它提供了从2D草图到复杂3D模型的完整设计流程，支持产品设计、机械工程和建筑等多个领域。

主要功能/亮点：
- **参数化建模**：通过修改历史记录中的参数轻松调整设计
- **2D草图与3D建模**：从2D约束几何体开始，构建复杂的3D对象
- **跨平台支持**：在Windows、macOS和Linux系统上运行
- **Python API**：强大的脚本能力，可自动化工作流程
- **工作台系统**：模块化设计，支持多种工作流程

典型应用场景：机械零件设计、建筑信息建模（BIM）、产品原型设计、3D打印准备。

## 2. 目录结构

FreeCAD采用模块化架构，清晰分离了核心功能、用户界面和特定领域模块。项目代码主要位于`src/`目录下，分为基础库(Base)、应用层(App)、界面层(Gui)以及各种专用模块(Mod)。核心几何引擎依赖OpenCASCADE，场景图使用Coin3D库实现。

```text
├── src/             # 源代码主目录
│   ├── Base/        # 基础工具库
│   ├── App/         # 应用核心逻辑
│   ├── Gui/         # 图形用户界面
│   ├── Mod/         # 功能模块（工作台）
│   ├── Main/        # 程序入口点
│   └── Build/       # 构建配置
├── data/            # 示例文件和测试数据
├── tests/           # 测试代码
├── tools/           # 开发工具
└── cMake/           # CMake构建系统模块
```

* **src/Base/**：提供基础工具类，包括数学库、文件处理、参数管理、Python绑定等基础设施。
* **src/App/**：应用核心逻辑，处理文档、对象、属性和事务，不依赖GUI。
* **src/Gui/**：基于Qt的图形用户界面实现，包括视图、工作台和交互控件。
* **src/Mod/**：各种功能模块（工作台），如Part、Sketcher、Draft等专业领域功能。
* **src/Main/**：包含程序入口点，分为命令行和GUI版本。

## 3. 系统架构与主流程

FreeCAD采用分层架构设计，实现了清晰的关注点分离和模块解耦。

### 架构层次

```
┌─────────────────────────────────────────────────────────┐
│                   用户界面层 (Gui)                      │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐    │
│  │   工作台    │  │   视图      │  │   命令      │    │
│  └─────────────┘  └─────────────┘  └─────────────┘    │
└─────────────────────────────────────────────────────────┘
                            ↓
┌─────────────────────────────────────────────────────────┐
│                  应用核心层 (App)                       │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐    │
│  │   文档      │  │   对象      │  │   属性      │    │
│  └─────────────┘  └─────────────┘  └─────────────┘    │
└─────────────────────────────────────────────────────────┘
                            ↓
┌─────────────────────────────────────────────────────────┐
│                   基础层 (Base)                          │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐    │
│  │  数学库     │  │  参数管理   │  │  Python绑定 │    │
│  └─────────────┘  └─────────────┘  └─────────────┘    │
└─────────────────────────────────────────────────────────┘
                            ↓
┌─────────────────────────────────────────────────────────┐
│              第三方库 (OpenCASCADE, Coin3D等)            │
└─────────────────────────────────────────────────────────┘
```

### 主要流程

1. **启动流程**：
   - `MainGui.cpp`或`MainCmd.cpp`作为入口点初始化应用程序
   - 调用`App::Application::init()`初始化核心系统
   - 初始化`Gui::Application`（GUI模式）
   - 加载模块和工作台
   - 进入主事件循环

2. **文档处理流程**：
   - `App::Application`管理文档生命周期
   - 创建新文档或打开现有文档
   - 文档包含`DocumentObject`，每个对象有属性和功能
   - 视图提供者（ViewProvider）处理可视化

3. **参数化建模流程**：
   - 用户创建对象并设置属性
   - 属性变化触发重新计算（recompute）
   - 对象依赖关系形成有向无环图
   - 系统按依赖顺序更新几何

### 核心设计模式

- **单例模式**：`App::Application`和`Gui::Application`作为单例
- **观察者模式**：通过`boost::signals2`实现事件通知
- **MVC模式**：分离模型(App)、视图(Gui)和控制器
- **工厂模式**：用于创建对象和视图提供者
- **事务模式**：支持撤销/重做功能

## 4. 核心功能模块

### 4.1 文档与对象系统 (App/Document)

文档系统是FreeCAD的核心，负责管理设计文件和所有对象。

- **主要功能**：
  - 创建、打开、保存和关闭文档
  - 管理文档对象和它们之间的依赖关系
  - 处理事务和撤销/重做
  - 参数化更新和重新计算

- **核心类**：
  - [App::Document](file:///workspace/src/App/Document.h)：文档容器，管理文档对象
  - [App::DocumentObject](file:///workspace/src/App/DocumentObject.h)：所有文档对象的基类
  - [App::Property](file:///workspace/src/App/Property.h)：对象属性的基类

- **关键流程**：
  ```
  用户操作 → 创建事务 → 修改属性 → 标记对象 → 重新计算 → 更新视图
  ```

### 4.2 工作台系统 (Gui/Workbench)

工作台是FreeCAD的用户界面组织方式，每个工作台针对特定任务进行了优化。

- **主要功能**：
  - 提供领域特定的工具和命令
  - 管理工具栏、菜单和界面布局
  - 可扩展架构，支持自定义工作台

- **核心类**：
  - [Gui::Workbench](file:///workspace/src/Gui/Workbench.h)：工作台基类
  - [Gui::WorkbenchManager](file:///workspace/src/Gui/WorkbenchManager.h)：工作台管理
  - [Gui::Command](file:///workspace/src/Gui/Command.h)：用户命令基类

### 4.3 视图与可视化系统 (Gui/ViewProvider)

视图系统负责3D场景的渲染和用户交互。

- **主要功能**：
  - 管理3D视图和场景图
  - 提供对象的可视化表示
  - 处理用户选择和编辑交互

- **核心类**：
  - [Gui::ViewProvider](file:///workspace/src/Gui/ViewProvider.h)：视图提供者基类
  - [Gui::Document](file:///workspace/src/Gui/Document.h)：GUI文档
  - [Gui::View3DInventor](file:///workspace/src/Gui/View3DInventor.h)：3D视图

### 4.4 几何建模 (Mod/Part)

Part模块是几何建模的核心，基于OpenCASCADE库。

- **主要功能**：
  - 提供基本几何元素（体、面、边、顶点）
  - 布尔运算（联合、差集、交集）
  - 几何变换和分析
  - STEP、IGES等格式导入导出

### 4.5 草图系统 (Mod/Sketcher)

草图工作台用于创建参数化2D草图，是3D建模的基础。

- **主要功能**：
  - 2D几何元素绘制
  - 约束系统（尺寸、几何关系）
  - 草图求解器

## 5. 核心 API/类/函数

### 5.1 App::Application

应用程序单例，是系统的核心入口点。

```cpp
class AppExport Application {
public:
    // 创建新文档
    App::Document* newDocument(const char * proposedName=nullptr, const char * proposedLabel=nullptr);
    
    // 打开文档
    App::Document* openDocument(const char * FileName=nullptr);
    
    // 获取活动文档
    App::Document* getActiveDocument() const;
    
    // 参数管理
    ParameterManager &GetUserParameter();
    
    // 信号（事件）
    boost::signals2::signal<void (const Document&)> signalNewDocument;
    // ... 更多信号
};
```

**用途**：管理整个应用程序生命周期，处理文档创建、打开和保存，管理参数设置，提供全局信号系统。

### 5.2 App::Document

文档类，包含所有文档对象。

**主要方法**：
- `addObject()`：向文档添加新对象
- `removeObject()`：从文档移除对象
- `recompute()`：重新计算文档中的对象
- `save()`/`restore()`：保存/恢复文档

**关键成员**：
- `_objects`：文档中的所有对象
- `_transactions`：事务历史，用于撤销/重做

### 5.3 App::DocumentObject

所有文档对象的基类。

**主要功能**：
- 属性管理
- 依赖关系处理
- 重新计算逻辑
- 持久性（序列化）

**重要方法**：
- `onChanged()`：属性变化回调
- `execute()`：执行对象功能
- `addProperty()`：动态添加属性

### 5.4 Gui::Application

GUI应用程序单例。

**主要功能**：
- 管理GUI文档
- 处理工作台切换
- 管理视图和命令

**重要方法**：
- `activateWorkbench()`：激活工作台
- `activeDocument()`：获取活动GUI文档
- `sendMsgToActiveView()`：向活动视图发送消息

### 5.5 Gui::ViewProvider

视图提供者基类，管理对象的可视化。

**主要功能**：
- 创建场景图节点
- 处理选择和高亮
- 管理编辑模式

**重要方法**：
- `attach()`：附加到文档对象
- `updateData()`：数据更新回调
- `setEdit()`/`unsetEdit()`：编辑模式管理

### 5.6 Base::Type

类型系统，用于运行时类型识别和工厂创建。

**主要功能**：
- 类型注册和查询
- 动态对象创建
- 类型层次结构管理

### 5.7 App::Property

属性基类，对象数据的容器。

**主要子类**：
- `PropertyFloat`：浮点数属性
- `PropertyVector`：3D向量属性
- `PropertyLink`：对象链接属性
- `PropertyShape`：形状属性

### 5.8 Python 绑定

FreeCAD提供了完整的Python API。

**关键模块**：
- `FreeCAD`：核心应用模块
- `FreeCADGui`：GUI模块
- `Part`、`Sketcher`等：各模块的Python接口

**示例代码**：
```python
import FreeCAD as App
doc = App.newDocument()
box = doc.addObject("Part::Box", "Box")
box.Length = 10
doc.recompute()
```

## 6. 技术栈与依赖

| 类别 | 技术/库 | 用途 | 溯源 |
|------|---------|------|------|
| 编程语言 | C++ | 核心功能实现 | [CMakeLists.txt](file:///workspace/CMakeLists.txt) |
| 编程语言 | Python | 脚本和扩展 | [pixi.toml](file:///workspace/pixi.toml) |
| 图形界面 | Qt6 | 用户界面框架 | [CMakePresets.json](file:///workspace/CMakePresets.json) |
| 几何引擎 | OpenCASCADE | 3D几何建模核心 | [pixi.toml](file:///workspace/pixi.toml) |
| 场景图 | Coin3D | 3D可视化 | [pixi.toml](file:///workspace/pixi.toml) |
| 绑定 | PyBind11 | C++/Python绑定 | [pixi.toml](file:///workspace/pixi.toml) |
| 构建系统 | CMake | 构建配置 | [CMakeLists.txt](file:///workspace/CMakeLists.txt) |
| 依赖管理 | Pixi | 开发环境管理 | [pixi.toml](file:///workspace/pixi.toml) |
| 数学库 | Eigen | 线性代数 | [pixi.toml](file:///workspace/pixi.toml) |
| 网格处理 | SMESH | 有限元网格 | [CMakeLists.txt](file:///workspace/CMakeLists.txt) |

**替代方案对比**：
- OpenCASCADE vs.其他几何内核：OCCT是开源且成熟的选择，提供完整的B-rep功能
- Qt vs.其他GUI框架：Qt提供跨平台支持和丰富的UI组件
- Coin3D vs.现代图形API：Coin3D基于Open Inventor，提供稳定的场景图管理

## 7. 关键模块与典型用例

### Part 模块 - 基础几何建模

**功能说明**：提供基础3D几何元素和操作。

**配置与依赖**：
- 依赖：OpenCASCADE
- 启用：默认包含

**示例代码**：
```python
import FreeCAD as App
import Part

# 创建文档
doc = App.newDocument()

# 创建基本形状
box = Part.makeBox(10, 10, 10)
cylinder = Part.makeCylinder(5, 10)

# 布尔运算
cut = box.cut(cylinder)

# 添加到文档
Part.show(cut)
doc.recompute()
```

### Sketcher 模块 - 2D参数化草图

**功能说明**：创建带约束的2D草图。

**配置与依赖**：
- 依赖：Part模块
- 约束求解器

**示例代码**：
```python
import FreeCAD as App
import Sketcher

doc = App.newDocument()
sketch = doc.addObject("Sketcher::SketchObject", "Sketch")

# 添加几何元素
sketch.addGeometry(Part.LineSegment(App.Vector(0,0,0), App.Vector(10,0,0)))
sketch.addGeometry(Part.LineSegment(App.Vector(10,0,0), App.Vector(10,10,0)))

# 添加约束
sketch.addConstraint(Sketcher.Constraint('Coincident', 0, 2, 1, 1))
sketch.addConstraint(Sketcher.Constraint('Horizontal', 0))
sketch.addConstraint(Sketcher.Constraint('Vertical', 1))
```

### 宏录制与自动化

**功能说明**：记录用户操作并生成Python脚本。

**使用指南**：
1. 点击 宏 → 宏录制
2. 执行操作
3. 停止录制
4. 编辑和保存宏

**常见问题**：
- 录制的宏可能需要手动清理
- 某些操作可能不会被录制

## 8. 配置、部署与开发

### 8.1 构建系统

FreeCAD使用CMake构建系统，支持多种配置：

**主要构建选项**：
- `BUILD_GUI`：是否构建GUI版本
- `BUILD_TESTING`：是否构建测试
- `FREECAD_USE_EXTERNAL_SMESH`：使用外部SMESH库
- `FREECAD_USE_PYBIND11`：使用PyBind11

### 8.2 开发环境设置

**使用Pixi（推荐）**：
```bash
# 安装依赖
pixi install

# 配置项目
pixi run configure

# 构建
pixi run build

# 运行
pixi run freecad
```

**标准CMake构建**：
```bash
mkdir build && cd build
cmake ..
make -j$(nproc)
./bin/FreeCAD
```

### 8.3 配置文件

- 用户配置：`~/.config/FreeCAD/`（Linux）
- 参数存储：使用XML格式
- 宏目录：可在首选项中配置

## 9. 监控与维护

### 9.1 日志系统

FreeCAD使用控制台输出和日志文件：

- 日志级别：Message、Warning、Error、Log
- 日志文件：`~/.local/share/FreeCAD/`（Linux）

**常见问题排查**：
- **几何问题**：检查OpenCASCADE版本和几何有效性
- **崩溃**：使用安全模式启动，禁用有问题的模块
- **性能问题**：检查对象数量和复杂度，考虑简化

## 10. 总结与亮点回顾

FreeCAD是一个功能强大且灵活的开源3D参数化建模软件。其主要优势包括：

- **模块化架构**：清晰的分层设计，易于扩展和维护
- **参数化核心**：强大的参数化建模能力，支持复杂设计
- **Python集成**：全面的脚本API，支持自动化和自定义
- **跨平台**：在主要操作系统上都能良好运行
- **活跃社区**：持续发展和改进的开源项目

FreeCAD不仅是一个CAD工具，更是一个平台，通过其工作台系统和Python API可以适应从机械设计到建筑、从有限元分析到3D打印的广泛应用场景。
