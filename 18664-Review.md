# 18-664 Software Refactoring 复习

> 整理日期：2026-11-29；已补充面向全英试卷的英文原文与答题表达。以 slides 中的 14 份课件、TicketN / Group Project 文档，以及本地 TicketNoobie、RefactoringTool 代码为依据。中文用于理解，英文用于识别题干、准确使用概念并组织答案。
>
> **英文内容的读法**：各章 `Original wording` 为课件、项目规格或 repo 中核对过的英文摘录，标注来源与 PDF 页码；只合并排版换行、还原断行连字符。`Exam-ready wording / paraphrase` 是为复习整理的英文表述，不冒充逐字原文。第 19.15 节另提供英文练习题与参考答案。
>
> 全英复习入口：[题干动词与术语辨析](#english-command-words) · [英文练习题与参考答案](#english-practice)。各知识章的 `.0` 小节集中列出原文与英文作答表达，后续小节保留中文细解。
>
> 阅读顺序：先读第 1、2、18 章建立主线；再读第 6、7 章做度量与检测题；第 10—14 章连读 TicketNoobie 的数据库、服务拆分与事务；最后独立完成第 19 章练习。
>
> 证据口径：**课件规则**是课程中的教学定义；**规格要求**是项目应达到的目标；**代码实况**是本次读取的工作区内容；**复习推演**是帮助理解的例子。三者不自动等价。本文未重新启动 Docker、运行两个项目的测试或验证 LLM 服务；引用的历史测试成绩均明确归属于项目记录。

<a id="contents"></a>
## 目录

1. [全课程主线与答题方式](#course-map)
2. [重构基础、软件退化与技术债](#foundations)
3. [设计原则：从 SOLID 到责任归属](#principles)
4. [重构操作与 Movie Rental 完整演进](#operations)
5. [设计模式：问题、结构、代价与辨析](#patterns)
6. [软件度量：定义、公式、计算与实现口径](#metrics)
7. [七种核心异味：从指标到检测器](#smells)
8. [RefactoringTool：AST、模块、数据流与代码入口](#tool)
9. [SEMI、Extract / Move 与自动重构安全性](#semi)
10. [TicketNoobie 数据库：范式、历史数据、Flyway](#database)
11. [TicketNoobie 架构诊断与服务边界](#architecture)
12. [User Service 提取：Strangler、JWT 与兼容性](#user-extraction)
13. [分布式事务：2PC、Saga、Outbox 与幂等](#transactions)
14. [A5 实际代码：持久化决策、恢复与切换](#a5)
15. [API 重构、Mockito 历史迁移与 OpenRewrite](#api)
16. [Spec-driven Refactoring 与构建工具](#spec)
17. [如何验证“行为保持”与“结构改善”](#verification)
18. [易错点与考前速查](#quick-review)
19. [练习题、参考解法与答题模板](#practice)
20. [资料索引与代码阅读路线](#sources)

<a id="course-map"></a>
## 1. 全课程主线与答题方式

来源：[S15] PDF 第 2—9、26—28 页；[S01] PDF 第 13—31 页。

### 1.0 英文原文与作答表达 / Original English and exam wording

左列帮助识别概念；中列为 **Original wording**；右列为 **Exam-ready wording（paraphrase）**。

| Concept / 题干关键词 | Original wording — 核对过的原文 | Exam-ready wording — 整理表达 |
| --- | --- | --- |
| Course loop | “One loop: observe, diagnose, transform, verify” — [S15], PDF p. 4 | Observe the evidence, diagnose the cause, apply a small transformation, and verify the required behavior. |
| Evidence before a fix | “Metrics give evidence. Smells give vocabulary.” — [S15], PDF p. 6 | Metrics quantify structural properties; smells identify suspicious structures; design principles explain the underlying risk. |
| Diagnose before changing | “Design principles explain why the structure is risky. Diagnose before you change.” — [S15], PDF p. 6 | The diagnosis determines the appropriate refactoring and the level at which it should be applied. |
| Exam reasoning | “Name the evidence, pick a level, propose a safe change, say how you verify it.” — [S15], PDF p. 27 | My answer should identify the evidence, explain the problem, propose a safe structural change, and state the verification strategy. |

**English answer model（整理，非逐字原文）**

> The evidence suggests a responsibility or dependency problem at the design level. I would make the smallest behavior-preserving change, run the relevant checks, and remeasure the original signal. A lower metric alone does not establish that the design or behavior is correct.

### 1.1 课程真正要求掌握什么

本课程研究的是：**如何用证据发现结构问题，选择合适层次的小步变换，并证明需要保持的行为仍然成立。**

必须能完成四件事：

1. **Diagnose**：从代码、依赖、schema、接口和变更痛点中诊断问题。
2. **Transform**：对代码、设计、数据库、API、架构实施结构变换。
3. **Defend**：解释为什么改、具体改什么、用什么证据验证。
4. **Transfer**：将同一套推理用于陌生案例，而非只记住 TicketNoobie 的类名。

考试风格以概念、设计辨析、事务权衡和课堂案例为主。期末课件说明 cumulative、individual、no AI。**具体考试时间存在课件内部冲突**：第 2 页写 Dec 8 2:30 PM PST，第 27—28 页仍写 Dec 7—14 窗口 / 待定；本文不将任何一项当作最新通知，安排应以课程正式通知为准。

### 1.2 一个闭环，五个层次

```mermaid
flowchart LR
    O[Observe: 收集证据] --> D[Diagnose: 定位原因与层次]
    D --> T[Transform: 最小安全变换]
    T --> V[Verify: 验证行为与数据]
    V --> R[Re-check: 结构真的改善了吗]
    R --> O
```

| 层次 | 观察什么 | 可能的变换 | 必须验证什么 |
| --- | --- | --- | --- |
| Code | 方法长、嵌套深、命名含糊 | Extract / Inline / Rename | 输出、返回值、异常、副作用 |
| Design | 责任错位、宽接口、具体类依赖 | Move Method、接口拆分、引入抽象或模式 | 协作关系、替换性、原有行为 |
| Database | 冗余事实、缺约束、旧数据不一致 | Expand → migrate → contract | 数据与含义不丢、旧库可升级 |
| API | 改名、签名变化、接口移除、语义变化 | 适配客户端、类型感知 recipe | 编译、行为契约、兼容性 |
| Architecture | 共享数据、所有权不清、事务耦合 | Extract Service、Strangler | 故障隔离、一致性、重试与补偿 |

自动化和 AI 是**产生变换的方式**，可以作用于多个层次；它们不替代上述闭环。

### 1.3 最通用的短答结构

> **Evidence → Diagnosis → Level → Transformation → Verification → Trade-off**

例：

> `Customer.statement()` 同时计算费用、积分并输出文本，且反复访问 Rental / Movie。它混合多个变化原因，并呈现 Feature Envy。先在代码层 Extract 费用计算，再在设计层 Move 到合适的领域对象；保留原有边界输入、费用、积分和 statement 文本测试。代价是增加方法和委托，需要检查调用与参数是否同步更新。

只写“Long Method，所以 Extract Method”通常少了两步：**为什么这个片段构成责任，以及如何验证没有改错。**

<a id="foundations"></a>
## 2. 重构基础、软件退化与技术债

来源：[S01] 第 13—24、30—32 页；[S02] 第 3—19 页；[S03] 第 5—10 页。

### 2.0 英文原文与作答表达 / Original English and exam wording

左列帮助识别概念；中列为 **Original wording**；右列为 **Exam-ready wording（paraphrase）**。

| Concept / 题干关键词 | Original wording — 核对过的原文 | Exam-ready wording — 整理表达 |
| --- | --- | --- |
| Refactoring | “A change made to the internal structure of software … without changing its observable behavior.” — [S01], PDF p. 13 | Refactoring improves internal structure while preserving required observable behavior. |
| Behavior preservation | “Required externally observable behavior remains valid after the transformation.” — [S01], PDF p. 13 | Return values, outputs, exceptions, persistent effects, and other contractual behavior must remain valid within the stated scope. |
| Technical debt | “Technical debt = faster now, slower later” — [S02], PDF p. 6 | Technical debt trades short-term delivery speed for additional future change cost. |
| **Floss refactoring** | “**Frequent**, **small** refactorings mixed with feature work and bug fixing.” — [S02], PDF p. 18 | Floss refactoring is continuous, small-scale improvement that makes the next change easier. |
| **Root canal refactoring** | “**Infrequent**, **concentrated** cleanup when deterioration has become a blocker.” — [S02], PDF p. 18 | Root canal refactoring is concentrated recovery work after degradation obstructs further development. |
| Strength of tests | “Tests are evidence — but the strength of the evidence depends on the tests, the scope of the change, and the risks.” — [S01], PDF p. 16 | Passing tests support behavior preservation only to the extent that their coverage matches the transformation risks. |

**English answer model（整理，非逐字原文）**

> This is a refactoring if it changes internal structure for a stated quality goal while preserving the required external contract. Adding a discount changes behavior and is a feature change. Fixing an authorization result is an intentional behavior change that should be recorded separately from the structural refactoring.

### 2.1 什么才是 refactoring

重构是改善软件内部结构、同时保持所要求的外部可观察行为的变换。

三个条件缺一不可：

- **有结构变换**：代码、数据表示、责任归属或系统边界发生变化。
- **有改善意图**：提高可理解性、可维护性、可演进性等。
- **有行为约束**：既有契约在规定范围内保持成立。

| 变更 | 判断 | 理由 |
| --- | --- | --- |
| 内部方法重命名并更新全部引用 | 一般属于重构 | 词汇改善，语义不变 |
| 新增折扣规则 | 功能变更 | 用户可观察价格改变 |
| 将计价逻辑移到 Movie | 可以是重构 | 责任变化，但价格与输出不变 |
| 升级依赖并适配旧客户端意图 | 可以是重构 | 实现与 API 用法变化，业务意图保持 |
| 单体拆成服务 | 可以是架构重构 | 必须明确兼容性及故障语义；拆分本身不保证行为保持 |
| 修复已有越权漏洞 | 行为修复 | 授权结果有意变化，应与纯结构重构区分记录 |

“外部行为”不限于返回值，还可能包括响应字段、错误码、异常、持久化结果、调用顺序及可见副作用。是否必须保持性能、响应时间或一致性，要看它们是否属于需求与契约。

### 2.2 行为相同为何仍可能难以判断

代码能编译不代表语义相同。例如 Pull Up Method 后，原来的字段引用可能绑定到父类的同名字段，或 `super`、动态分派含义改变。

重构前至少明确：

1. 哪些输入属于支持范围？异常、负数、零值是否已有规定？
2. 哪些输出或副作用必须保持？
3. 当前奇怪行为是要暂时固定，还是另立任务修复？
4. 改动是否跨越了事务、权限或部署边界？

### 2.3 Software decay 与 technical debt

**Software decay / degradation** 是结果：软件变得比应有状态更难理解和修改。

常见来源：需求变化后补丁累积；依赖不断增长；临时方案成为长期结构；测试与文档不足；职责持续漂移。

**Technical debt** 强调时间上的交换：现在少花设计、测试和清理成本，以后用额外协调、缺陷与交付时间支付利息。

- Principal：消除结构问题所需工作。
- Interest：问题未解决时，每次变更额外付出的成本。
- 债务可以是有意识的工程取舍，关键是是否理解并管理利息。
- 不应仅因代码“看起来旧”就全面重写；先找到下一次真实变化受到什么阻碍。

### 2.4 Floss 与 root canal

| 方面 | Floss refactoring | Root canal refactoring |
| --- | --- | --- |
| 频率 | 频繁、小步 | 偶发、集中 |
| 场景 | 功能开发、修 bug 时顺手改善 | 退化已阻碍后续工作 |
| 目的 | 让下一次改动更容易 | 恢复已经难以演进的结构 |
| 例子 | 加 HTML 输出前先分离计价 | 暂停功能几天，解开循环依赖 |

它们使用的重构操作可以相同，区别是**上下文、规模和目的**，不是 Extract 属于哪一种、Move 属于哪一种。

<a id="principles"></a>
## 3. 设计原则：从 SOLID 到责任归属

来源：[S03] 第 10—31 页；[S06] 第 7、53—56 页；[S15] 第 9、16 页。

### 3.0 英文原文与作答表达 / Original English and exam wording

左列帮助识别概念；中列为 **Original wording**；右列为 **Exam-ready wording（paraphrase）**。

| Concept / 题干关键词 | Original wording — 核对过的原文 | Exam-ready wording — 整理表达 |
| --- | --- | --- |
| SRP — Single Responsibility Principle | “One reason to change” — [S03], PDF p. 10 | A module should have one reason to change; separate responsibilities that evolve for different reasons. |
| OCP — Open/Closed Principle | “Extend without editing stable code” — [S03], PDF p. 10 | Localize an expected variation so that new behavior can be added without repeatedly modifying stable client logic. |
| LSP — Liskov Substitution Principle | “Subtypes preserve expectations” — [S03], PDF p. 10 | A subtype must preserve the behavioral expectations of clients using the supertype. |
| ISP — Interface Segregation Principle | “Clients should not be forced to depend on methods they do not use.” — [S03], PDF p. 15 | Split a broad interface into capability-specific contracts so that clients depend only on supported operations they need. |
| DIP — Dependency Inversion Principle | “Depend on abstractions” — [S03], PDF p. 10 | High-level policy should depend on an abstraction rather than a concrete implementation detail. |
| Responsibility and change | “Choose the boundary that localizes the most likely future changes.” — [S03], PDF p. 29 | Choose responsibility boundaries using data ownership, policy ownership, expected change, and coupling. |

**English answer model（整理，非逐字原文）**

> The interface promises capabilities that some implementations cannot meaningfully support. This is an ISP problem because clients must know concrete implementation details to avoid unsupported operations. I would extract smaller capability interfaces and verify that every supported operation retains its original behavior.

### 3.1 SOLID 速查与实际诊断

| 原则 | 核心问题 | 典型证据 | 改进方向 |
| --- | --- | --- | --- |
| SRP | 一个模块为何改变？ | 计价、持久化、排版在一个方法；不同需求反复修改同一类 | 分离变化原因，形成内聚职责 |
| OCP | 新变化能否局部扩展？ | 新增类型要改许多平行 switch | 将真实变化点封装为多态或策略 |
| LSP | 子类型是否保持上层契约？ | 子类拒绝原本承诺的操作、改变关键后置条件 | 修正抽象或继承关系 |
| ISP | 客户端是否被迫依赖不需要的能力？ | 每个实现都有一些只能抛“不支持”的接口方法 | 按能力拆分接口 |
| DIP | 高层策略是否依赖具体细节？ | Main 直接依赖 LegacyRepository；业务调用具体支付实现 | 高低层共同依赖合适抽象，细节实现抽象 |

补充原则：Separation of Concerns、modularity、encapsulate what varies、program to interfaces、favor composition over inheritance。

**原则用于解释风险，不用于数接口数量。** 一个只有三个方法的接口仍可能违反 ISP；大量接口也不自动满足 DIP。

### 3.2 CoffeeMachine：ISP 的标准解释

原始契约同时暴露：

```java
interface CoffeeMachine {
    void addGroundCoffee(GroundCoffee coffee);
    CoffeeDrink brewFilterCoffee();
    CoffeeDrink brewEspresso();
}
```

BasicCoffeeMachine 只支持 filter；EspressoMachine 只支持 espresso。两者都有一个操作只能在运行时拒绝。

**诊断链**：接口承诺能力 → 某些实现无法有意义地提供 → 客户必须知道具体类型才能安全调用 → 抽象泄漏。

可按能力拆分：

```java
interface CoffeeMachine {
    void addGroundCoffee(GroundCoffee coffee);
}
interface FilterCoffeeMachine extends CoffeeMachine {
    CoffeeDrink brewFilterCoffee();
}
interface EspressoCoffeeMachine extends CoffeeMachine {
    CoffeeDrink brewEspresso();
}
```

验证支持的冲泡行为仍相同，客户端依赖自己需要的能力，实现不再包含仅用于拒绝能力的占位方法。ISP 是课件的主要诊断；从替换契约讨论 LSP 也有意义，但应先说清楚原抽象到底承诺了什么。

### 3.3 责任不只由“谁有字段”决定

四个判断维度：

1. **Data**：谁拥有事实？例如 Rental 拥有租赁天数。
2. **Policy**：谁拥有规则？例如电影分类定义价格策略。
3. **Change**：哪些规则最可能一起改变？
4. **Coupling**：放在哪里能减少对外部结构的了解？

积分逻辑的合理位置取决于需求：

- 如果积分奖励的是“本次租赁事件”，Rental 是合理归属。
- 如果计价与积分都随电影分类变化，Movie / Price 更适合拥有这组策略。
- 如果未来规则取决于会员等级，就需要重新评估 Customer / loyalty policy 的责任。

所以 Fowler 的 `Customer → Rental → Movie → Price` 不是前一步“完全错误”，而是每一步逐渐暴露下一层变化边界。

### 3.4 University Management：期末需会读的图

本地没有提供该案例的独立源码仓库；以下仅基于 [S15] 第 16 页以及 [S13] 的示例，不冒充本地实现审计。

- PaymentProcessor、Department、Professor 对具体 paycheck 的依赖被收敛到抽象 `Paycheck`，体现 DIP。
- `Department.getPaycheck()`、`Paycheck.addBonus(bonus, NStud)` 体现行为向数据和规则归属处移动。
- 类型码以 `EmploymentType` enum 表达，减少含糊常量。
- ShippingService 对具体 Ship / Truck 的使用改为依赖 `Transport.deliver()`。
- LegacyRepository 冻结时，通过 Adapter 满足新接口，详见第 16 章。

答图题时指出**哪条依赖箭头指向细节、引入什么抽象、哪一端实现它**，比只写“使用 DIP”更完整。

<a id="operations"></a>
## 4. 重构操作与 Movie Rental 完整演进

来源：[S02] 第 10—31 页；[S03] 第 24—31 页；[S04] 第 9—23 页；项目 fixture：[R-MOVIE]。

### 4.0 英文原文与作答表达 / Original English and exam wording

左列帮助识别概念；中列为 **Original wording**；右列为 **Exam-ready wording（paraphrase）**。

| Concept / 题干关键词 | Original wording — 核对过的原文 | Exam-ready wording — 整理表达 |
| --- | --- | --- |
| Extract / Inline | “Change the boundary of a unit” — [S02], PDF p. 10 | Extract Method gives a cohesive fragment its own named boundary; Inline Method removes indirection that no longer adds value. |
| Move | “Change where responsibility lives” — [S02], PDF p. 10 | Move Method relocates behavior toward the object that owns the relevant data or policy, while repairing receivers and references. |
| Hierarchy | “Change inheritance structure” — [S02], PDF p. 10 | Pull Up centralizes genuinely shared behavior; Push Down places behavior in the subtype that needs it. |
| Rename | “Change the vocabulary” — [S02], PDF p. 10 | Rename improves the vocabulary of the code and must update references to the same declaration consistently. |
| Reference repair | “Update callers, parameters, imports, or hierarchy links.” — [S02], PDF p. 15 | A transformation must update affected callers, argument lists, imports, visibility, and member references. |
| Live-in / live-out context | “Infer the parameters and return type needed to preserve behavior.” — [G-SPEC], project specification | Values read from outside the fragment become inputs; values written in the fragment and used later must be returned or otherwise preserved. |

**English answer model（整理，非逐字原文）**

> I would first extract the amount calculation from Customer.statement(). The fragment needs the rental information as input and produces the amount as output. I would then move the responsibility toward Movie, adapt the call chain and arguments, and preserve the exact pricing and statement behavior.

### 4.1 四类操作及安全条件

| 类型 | 操作 | 解决的结构问题 | 特别检查 |
| --- | --- | --- | --- |
| Boundary | Extract / Inline Method | 责任或抽象层次混杂；无益间接层 | 输入、输出、局部作用域、控制流 |
| Responsibility | Move Method / Field | 行为离事实与策略太远 | receiver、参数、this、可见性、调用者 |
| Hierarchy | Pull Up / Push Down / Extract Superclass | 继承中的职责位置不合适 | 字段遮蔽、override、super、替换契约 |
| Vocabulary | Rename Method / Field | 名字不能表达意图 | 绑定到同一声明的全部引用、外部 API |

共同节奏：**Check preconditions → Change structure → Repair references → Verify behavior**。

### 4.2 Extract Method 的输入输出推导

复习推演：

```java
// before
double total = 0;
double amount = base + rate * days;
total += amount;
```

若只抽计算 `amount` 的语句：

```java
double total = 0;
double amount = amountFor(base, rate, days);
total += amount;

double amountFor(double base, double rate, int days) {
    return base + rate * days;
}
```

- Live-in：片段读到、但由片段外定义的局部值，通常成为参数。
- Live-out：片段产生、且后续仍要使用的局部值，通常成为返回值。
- 字段访问不一定成为参数；同类提取可继续用 `this`，但以后 Move 时必须重新考虑。
- 多个 live-out 不能只返回其中一个；可以使用合适的结果对象，或拒绝该候选并解释限制。
- 修改对象的内容与重新给参数赋值不同：Java 传递的是值，参数重新赋值不会自动改变调用方局部变量。

### 4.3 Move Method 不是剪切粘贴

假设原代码是 `Customer.amountFor(Rental r)`，新职责放到 Rental：

```java
// before
double amountFor(Rental r) {
    return r.getMovie().charge(r.getDays());
}

// after, in Rental
double amount() {
    return movie.charge(daysRented);
}
// caller
double value = rental.amount();
```

receiver 从 Customer 变为 Rental；参数 `r` 可能消失；`r` 的字段和方法引用变为对目标对象自己的访问。若方法仍依赖 Customer 状态，需要传入必要数据、保留委托，或判定当前移动不合适。

还必须核对：重载 / 覆盖、静态成员、checked exception、imports、访问修饰符、所有调用点，以及接收者表达式的求值次数和副作用。

### 4.4 Movie Rental 原始问题

`Customer.statement()` 同时负责：

1. 按电影类型和天数计算费用。
2. 计算 frequent renter points。
3. 累加总价与积分。
4. 生成文本账单。

当前本地示例的访问链是 `Rental → Tape → Movie`；部分课件为简化省略 Tape。

| 类型 | 费用规则 | 典型边界 |
| --- | --- | --- |
| REGULAR | 2 + max(0, days − 2) × 1.5 | 第 2 / 3 天 |
| NEW_RELEASE | days × 3 | 第 1 / 2 天，及测试中的特殊输入 |
| CHILDREN / CHILDRENS | 1.5 + max(0, days − 3) × 1.5 | 第 3 / 4 天 |

积分基础为 1；NEW_RELEASE 且天数 > 1 时再加 1。不同材料中常量名略有区别，应按实际输入源码绑定，而非硬编码某个拼写。

### 4.5 为什么新增 HTML 是诊断机会

直接复制 `statement()` 成 `htmlStatement()` 会复制价格与积分知识。以后改价时必须同步修改多份逻辑。

问题是**重复的变化原因**。合理目标是：两种展示共享领域计算，各自只控制格式。

### 4.6 安全演进路径

```text
Customer.statement: pricing + points + totals + formatting
    ↓ Extract amount / points
Customer.amountFor(rental), pointsFor(rental)
    ↓ Move toward Rental
Rental.amount(), Rental.points()
    ↓ 将随电影分类变化的策略继续下沉
Rental → Tape → Movie.getAmount(days), Movie.getPoints(days)
    ↓ Replace Type Code with State
Movie → Price abstraction → Regular / NewRelease / Children
```

Replace Temp with Query 可将 totals 变为共享查询，供多种输出使用；要保留迭代、计算和副作用语义，不能只为消除临时变量而重复执行有副作用的逻辑。

### 4.7 课堂演进、启发式与项目验收的区别

课件 [S09] 第 72 页的调用计数示例为 Rental 9、Tape 3、Movie 3。单纯“最大调用次数”会先选 Rental。

但 [G-SPEC] 对 RefactoringExample 的最终要求是：**amount 责任由 Movie 拥有，Customer.statement() 使用迁移后的行为。** 可以逐步经 Rental / Tape 传递所需天数与委托，但最后不能停在任意一个外部类就声称达成这个例子的目标。

该规格只把 amount 作为此例必需变换，**没有额外要求必须抽取积分**。这是识别需求范围的好例子。

<a id="patterns"></a>
## 5. 设计模式：问题、结构、代价与辨析

来源：[S04]；[S06] 第 9—33 页；[S13] 第 17—26 页；[S15] 第 13—14 页。

### 5.0 英文原文与作答表达 / Original English and exam wording

左列帮助识别概念；中列为 **Original wording**；右列为 **Exam-ready wording（paraphrase）**。

| Concept / 题干关键词 | Original wording — 核对过的原文 | Exam-ready wording — 整理表达 |
| --- | --- | --- |
| State | “Allow an object to alter its behavior when its internal state changes” — [S04], PDF p. 13 | State is appropriate when an object delegates behavior according to its current condition or lifecycle state. |
| Strategy | “A client or configuration selects an interchangeable algorithm.” — [S04], PDF p. 21 | Strategy represents a selected approach to performing a task, rather than the lifecycle state of the context. |
| Visitor | “Each node accepts a visitor; each visitor owns one analysis.” — [S04], PDF p. 30 | Visitor separates operations from a relatively stable family of element types, making new analyses easier to add. |
| Composite | “Composite models the structure; Visitor adds operations over that structure.” — [S04], PDF p. 33 | Composite represents recursive part-whole containment and lets clients treat leaves and groups uniformly. |
| Bridge | “Separate dimensions that vary independently” — [S06], PDF p. 27 | Bridge separates two independent dimensions into collaborating hierarchies and avoids a combinatorial subclass explosion. |
| Object adapter | “Wraps an Adaptee field; works with its subclasses” — [S13], PDF p. 22 | An object adapter implements the target interface and delegates through a contained adaptee instance. |
| Class adapter | “Class: one concrete Adaptee, fixed at compile time.” — [S13], PDF p. 22 | A class adapter uses inheritance from an adaptee and is tied to that concrete superclass in Java. |
| Singleton | “use Singleton for a proven uniqueness invariant — not merely for convenient access.” — [S04], PDF p. 36 | Singleton requires a concrete invariant that multiple instances would violate; convenient global access is insufficient justification. |

**English answer model（整理，非逐字原文）**

> Visitor and Composite are complementary. Composite describes the recursive AST structure, while Visitor adds operations such as complexity analysis over that structure. Visitor is attractive because the node types are relatively stable and the set of analyses grows; its trade-off is that new element types can affect many visitors.

### 5.1 先问三个问题

1. Problem：当前变化压力是什么？
2. Solution shape：哪些责任协作，变化被放在哪里？
3. Consequences：获得何种灵活性，又增加了哪些间接层与复杂度？

模式是有证据支撑的重构目标。不能只因代码里有一个 switch 就建立一套层级。

### 5.2 State 与 Strategy

| 比较 | State | Strategy |
| --- | --- | --- |
| 意图 | 行为随对象当前状态改变 | 用可替换算法完成任务 |
| 问题 | 对象现在处于什么状态？ | 现在选哪一种算法？ |
| 选择 / 转换归属 | Context / 状态转换规则协调 | 客户或配置选择算法 |
| 课程例子 | Movie 按当前分类委托 Price | 客户配置某种计算或排序算法 |
| 结构 | Context 持有抽象 State | Context 持有抽象 Strategy |

结构相似，意图不同。不能凭“运行时能替换对象”单独判断，因为两者都可以动态替换。

Movie 的 State 结构：

```java
abstract class Price {
    abstract double charge(int days);
    int points(int days) { return 1; }
}
final class NewReleasePrice extends Price {
    double charge(int days) { return days * 3; }
    int points(int days) { return days > 1 ? 2 : 1; }
}
class Movie {
    private Price price;
    double charge(int days) { return price.charge(days); }
    int points(int days) { return price.points(days); }
    // 分类改变时更换 price；Movie 本身的 Java 类型不变。
}
```

迁移时可以保留旧 `setPriceCode` / 查询接口作为兼容入口。类型选择逻辑可能仍存在于创建 / 转换边界；收益是**多种业务行为不再重复同一类型判断**，不是宣称系统再也没有 switch。

### 5.3 Visitor：稳定节点类型，持续增加分析

RefactoringTool 需要对同一套 JDT AST 做 LOC、CC、调用收集等操作。若每新增一种分析都修改所有节点类，职责与依赖会混在一起。

Visitor 将分析封装为独立对象：

```java
CyclomaticComplexityVisitor visitor = new CyclomaticComplexityVisitor();
method.getNode().accept(visitor);
double complexity = visitor.getCyclomaticComplexity();
```

- AST 节点决定访问的节点类型；visitor 在 `visit(IfStatement)` 等方法中执行分析。
- 不同 visitor 保存自己的累计结果。
- 新增分析容易；若元素类型频繁增加，可能需要修改多个 visitor。
- JDT 提供 AST 类型与遍历机制；项目主要扩展 visitor，而非自行实现整套解析器。

### 5.4 Composite：递归整体与部分

AST 中 declaration、statement、expression 构成树；叶子与容器具有共同节点抽象，容器包含子节点。

```mermaid
flowchart TD
    U[CompilationUnit] --> C[TypeDeclaration]
    C --> M[MethodDeclaration]
    M --> B[Block]
    B --> I[IfStatement]
    I --> E[Expression]
    I --> R[ReturnStatement]
```

Composite 描述树的结构；Visitor 描述树上的操作。二者解决不同问题，可以组合使用。

`CompositeSmellDetector` 则统一持有 `SmellDetector` 列表并合并结果：组合检测器本身也遵循检测抽象。这是另一处组合模式思路，不要与 AST 的树节点混为同一个实现。

透明 Composite 若要求所有 Leaf 都实现 `add/remove`，可能迫使叶子拒绝无意义操作。可以将管理子节点的能力留给 composite 类型，以权衡统一性与 ISP。

### 5.5 Bridge 与 Composite

| 比较 | Bridge | Composite |
| --- | --- | --- |
| 问题 | 两个独立变化维度导致子类组合爆炸 | 递归 part-whole 结构 |
| 关键关系 | Abstraction 持有 Implementor | Composite 持有 Component 子节点 |
| 例子 | Urgent / Reminder × Email / SMS | 文件与文件夹、形状与形状组 |
| 增长形状 | 从组合数量 m×n 向两套层级 m+n 转移 | 统一递归处理树 |
| 主要代价 | 两套抽象与委托增加理解成本 | 共同接口设计困难；业务必须适合树 |

“用了 composition”不足以判断模式，关键是**独立维度还是递归包含**。

### 5.6 Object Adapter 与 Class Adapter

```java
// Object adapter：组合
class Adapter implements Target {
    private final Adaptee adaptee;
    Adapter(Adaptee adaptee) { this.adaptee = adaptee; }
    public void request() { adaptee.specificRequest(); }
}

// Class adapter：Java 中用 extends + implements 表达
class Adapter2 extends Adaptee implements Target {
    public void request() { specificRequest(); }
}
```

| 方面 | Object Adapter | Class Adapter |
| --- | --- | --- |
| 关系 | 持有被适配对象 | 继承被适配类 |
| 灵活性 | 可注入 Adaptee 或其子类实例 | 固定某个具体父类 |
| Java 约束 | 不占用类继承位置 | 受单继承、final、构造器等限制 |
| 课程落地 | 包装冻结的 LegacyRepository | 课件用于比较 |

Adapter 不一定改方法名；即使方法名相同，只要把旧对象适配为客户端所需的类型契约，也是在适配。

### 5.7 Adapter、Facade、Decorator、Proxy

| 模式 | 接口关系与意图 |
| --- | --- |
| Adapter | 满足客户端预期的另一接口，复用既有行为 |
| Facade | 为整个子系统提供更简单的入口 |
| Decorator | 保持共同接口，增加职责 |
| Proxy | 保持目标访问形态，控制远程访问、权限、延迟加载等 |

TicketNoobie 以代理保持公开 URL；`UserServiceClient` 封装远程 HTTP。按架构职责称 proxy / gateway 很自然，不必声称它严格复刻了 GoF 的同一 Java 接口结构。

### 5.8 Singleton 何时成立

必须能说出“多个实例会破坏什么具体不变量”，而不只是“到处方便访问”。

项目中的 AggregateMetricValues、CallGraph、ToolParameters 使用 singleton 思路。需要警惕隐藏依赖、共享可变状态、跨分析污染和测试隔离；同进程多次分析时应明确重置与生命周期。

DI 容器管理的单实例不等于必须实现全局 `getInstance()`。唯一性需求与全局访问需求应分开判断。

<a id="metrics"></a>
## 6. 软件度量：定义、公式、计算与实现口径

来源：[S07]；[S11] 第 10—26、44 页；代码：[R-CC]、[R-TCC]、[R-LOC]。

### 6.0 英文原文与作答表达 / Original English and exam wording

左列帮助识别概念；中列为 **Original wording**；右列为 **Exam-ready wording（paraphrase）**。

| Concept / 题干关键词 | Original wording — 核对过的原文 | Exam-ready wording — 整理表达 |
| --- | --- | --- |
| Cyclomatic complexity | “It measures the number of linearly independent paths” — [S07], PDF p. 9 | Cyclomatic complexity counts linearly independent control-flow paths, not all combinations of branch outcomes. |
| Two if statements | “Two independent if statements create four possible combinations, but cyclomatic complexity is 3.” — [S07], PDF p. 9 | Using decisions plus one, two independent if statements give CC = 1 + 2 = 3. |
| Fan-out | “How many external units does this unit use?” — [S07], PDF p. 13 | Fan-out measures outgoing dependencies: the external units used by the unit being analyzed. |
| Fan-in | “How many units depend on this unit?” — [S07], PDF p. 13 | Fan-in measures incoming dependencies: the units that depend on the unit being analyzed. |
| LCOM | “Higher LCOM usually means lower cohesion” — [S07], PDF p. 17 | For the stated LCOM variant, a higher lack-of-cohesion value usually indicates weaker cohesion. |
| TCC | “Higher TCC usually means higher cohesion” — [S07], PDF p. 17 | TCC is the proportion of connected public-method pairs among all eligible pairs; a higher value indicates stronger measured cohesion. |
| ChangingClasses ambiguity | ““CC” here means ChangingClasses, not cyclomatic complexity.” — [S11], PDF p. 26 | I must identify whether CC means control-flow complexity or the number of caller classes before applying the formula. |
| Metric context | “Reducing a number may harm readability or move complexity elsewhere.” — [S07], PDF p. 25 | A metric decrease is useful evidence only if the responsibility structure and required behavior also improve or remain valid. |

**English answer model（整理，非逐字原文）**

> For this method, I count the decision points under the specified visitor rules and add the base path of one. For cohesion, I state the eligible methods and field-access rules before counting pairs. Metric values from different tools are not comparable unless their definitions and analyzed populations match.

### 6.1 四类度量

| 维度 | 关注 | 例子 | 不能单独证明的事 |
| --- | --- | --- | --- |
| Size | 有多少代码或成员 | LOC、NOM、NOAM | 规模大不等于多职责 |
| Complexity | 控制流有多少独立路径 | CC、WMC、MaxNesting | CC 低不等于责任合理 |
| Coupling | 依赖别人或被别人依赖多少 | CBO、fan-in/out、CINT、CDISP | 依赖存在不等于依赖错误 |
| Cohesion | 单元中的内容是否相关 | LCOM、TCC | 共享字段不等于业务职责相同 |

使用方式：signal → inspect → hypothesis → refactor → re-check。

### 6.2 LOC：先问计数规则

- Physical LOC 按物理行定义；是否排除空行、注释，要说明口径。
- Logical LOC 按语句或逻辑单元定义。
- 本项目 MLOC 使用 AST 节点起始行及特定结束花括号行的去重集合，不简单等于编辑器显示的全部行。
- 当前 `TypeLOCCalculator` 对整个 CompilationUnit 计数，包括 package / imports；它不是严格按某一类的起止范围计数。同文件多类时尤其要留意。

因此“文件有 40 行”和“工具 MLOC 是 40”不是同一断言。

### 6.3 Cyclomatic Complexity

对单个连通的控制流图：

```text
V(G) = E − N + 2
常用决策计数法：CC = 1 + decision points
```

CC 表示**线性独立路径数**，不是所有输入组合或所有可能执行路径的总数。两个独立 if 有四种真假组合，但 `CC = 3`。

```java
double fee(boolean premium, int days) {
    if (premium) return 0;       // +1
    if (days > 7) return 20;     // +1
    else if (days > 2) return 10;// +1
    return 5;
}
// CC = 1 + 3 = 4
```

四条代表路径：premium；非 premium 且 days>7；非 premium 且 2<days≤7；非 premium 且 days≤2。

CC 可以指导 basis-path 测试规模，**不保证 CC 个测试足以验证全部业务行为**，也不保证每条理论路径都可行。

### 6.4 当前 Java visitor 的 CC 口径

| 构造 | 当前 visitor 的处理 |
| --- | --- |
| 普通方法 | 基础值 1 |
| if、for、foreach、while、do | 每个 +1 |
| SwitchCase | 每个 AST SwitchCase +1 |
| catch、三元 `?:` | 每个 +1 |
| `&&`、`\|\|` | 每个短路连接点 +1；extended operands 也计入 |
| switch 节点本身 | 不额外加 1 |
| 匿名类、局部类型声明 | 跳过，避免其方法重置外层累计值 |

**代码与注释差异**：`visit(SwitchCase)` 注释写“不含 default”，但当前实现无条件递增，因此存在 default 时也会计入。算题应说明按课堂一般定义还是按该 visitor 执行。

例如 `if (a && b || c)`：按此 visitor，基础 1 + if 1 + `&&` 1 + `||` 1 = 4。

### 6.5 WMC 与 MaxNesting

- WMC（Weighted Methods per Class）：本课程工具口径为各方法 CC 的和。
- MaxNesting：最深控制结构嵌套层次，具体哪些节点递增由实现决定。
- Extract 往往降低最大单方法 CC，但不保证 WMC 减少。

推演：原方法 CC=15，抽走 6 个决策后，剩余方法 CC=9，新方法 CC=7；两者都比 15 小，但和为 16。新增方法自带基础路径 1，这不是凭空增加了一个业务分支。

### 6.6 Coupling：fan-out 与 fan-in

```text
A 调用 B
A 对 B 构成 fan-out
B 被 A 使用，构成 B 的 fan-in
```

| 指标 | 本课程含义 | 去重单位 |
| --- | --- | --- |
| CBO | 类与其他类的耦合数量，口径依工具 | 类 |
| CINT | 当前方法调用的外部不同方法 / 构造器数量 | 方法绑定 |
| CDISP | 不同 provider 类数 / CINT；CINT=0 时取 0 | 类数比率 |
| ChangingMethods | 调用当前方法的不同方法数量 | caller 方法 |
| ChangingClasses | 这些 caller 所属的不同类数量 | caller 类 |

若某方法调用 2 个外部类中的 6 个不同方法，则 `CINT=6，CDISP=2/6≈0.333`。在循环里重复调用同一方法，不能直接当成多个不同 CINT。

**缩写陷阱**：某些 Shotgun Surgery 资料用 CC 指 ChangingClasses；其他地方 CC 常指 cyclomatic complexity。必须看全名。

### 6.7 LCOM1：方法对与字段集合

设每个实例方法访问字段集合为 `I_i`，只计无序方法对 `i<j`：

```text
P = 不共享字段的方法对数量
Q = 至少共享一个字段的方法对数量
LCOM1 = max(0, P − Q)
```

例：

```text
m1 → {a,b,e}
m2 → {a,e}
m3 → {x,y}
```

三对中 m1/m2 相关，其余两对不相关：`Q=1，P=2，LCOM1=1`。

局限：不同结构可能都得到 0；通过 getter 间接访问字段时，定义是否追踪调用会影响结果；局部变量 `a` 不能仅凭同名当作字段 `a`。

### 6.8 LCOM2 与 LCOM3：本课工具的类级公式

令 `m` 为参与计算的实例方法数，`a` 为实例字段数，`s` 为每个方法所访问实例字段数的总和：

```text
LCOM2 = 1 − s / (m × a)
LCOM3 = (m − s/a) / (m − 1)
```

通常数值越大，表示越不内聚。方法范围、字段范围及继承字段的处理仍需看实现。

边界约定：工具在 `m=0 或 a=0` 时 LCOM2 返回 0；LCOM3 在 `m≤1 或 a=0` 时返回 0，避免除零 / NaN。

例：`m=4，a=1，s=3`：

```text
LCOM2 = 1 − 3/4 = 0.25
LCOM3 = (4 − 3) / 3 = 1/3
```

### 6.9 LCOM4：连通分量

- 节点是方法。
- 两方法共享字段，或存在符合工具口径的类内调用时连边。
- LCOM4 为无向图连通分量数。

LCOM4=1 表示图连通；>1 提示存在不同方法群，可进一步考虑 Extract Class。它不是“数值越接近 0 就越好”的同一种 LCOM。

同一类可以 LCOM1=0、LCOM4=2、TCC=1：它们选择的方法群和连接标准不同。例如只有一个 public 方法时 TCC 按约定为 1，但另一个 static 方法仍可能在 LCOM4 图中孤立。

### 6.10 TCC：Tight Class Cohesion

```text
N  = 参与计算的 public 方法数
NP = N(N−1)/2
NDC = 共享至少一个字段的 public 方法对数
TCC = NDC / NP
```

当前工具会考虑直接字段访问，以及一定范围内通过被调用方法访问字段的关系；不是无限深的完整程序数据流分析。

示例：三个 public 方法中，m1 不访问字段，m2/m3 都访问字段 a：

```text
NP=3；NDC=1；TCC=1/3
```

若 `N≤1`，工具约定 TCC=1.0。这个默认值不证明类一定符合业务 SRP。

### 6.11 三种特别容易混淆的“LCOM”

| 出现场景 | 分析单位 | 本文采用的定义 |
| --- | --- | --- |
| 类级 LCOM1 | 方法与类字段 | max(0, P−Q) |
| 类级 LCOM2 | 方法与类字段 | 1−s/(m×a) |
| SEMI method-body LCOM2 | 语句与变量 / 调用相关性 | max(0, 不相关语句对−相关语句对) |

[S09] 内嵌的不同文献也使用不同编号。**写公式时必须同时写分析单位与定义，不能因为名字都叫 LCOM2 就互换。**

**English formula explanations（整理，非逐字原文）**

| Metric | How to explain the calculation in English |
| --- | --- |
| CC | Start with one base path, then add the decision points recognized by the specified counting rule. For a single connected control-flow graph, use E − N + 2. |
| WMC | Sum the cyclomatic complexities of the methods included in the class measurement. Extracting a method can lower maximum method complexity without lowering this sum. |
| LCOM1 | Let P be the number of unordered method pairs that share no instance field, and Q the number that share at least one. Return max(0, P − Q). |
| Class-level LCOM2 | Let m be the number of eligible instance methods, a the number of instance fields, and s the sum of the distinct instance fields accessed by each method. Compute 1 − s/(m × a), with the implementation's boundary conventions. |
| Class-level LCOM3 | Using the same m, a, and s, compute (m − s/a)/(m − 1). State how zero fields and at most one method are handled. |
| LCOM4 | Build an undirected method graph with edges for the specified shared-field and intra-class call relations, then count its connected components. |
| TCC | Divide the number of connected public-method pairs by N(N − 1)/2. Specify the connection rule and the convention for N ≤ 1. |
| CINT / CDISP | Count distinct external methods or constructors, rather than execution frequency. Divide the number of distinct provider classes by that count to obtain dispersion; handle zero intensity explicitly. |
| SEMI method-body LCOM2 | Here the pairs are statement-index rows, not methods. Subtract related pairs from unrelated pairs and clamp the result at zero. Do not substitute the class-level LCOM2 formula. |
| SEMI benefit | Subtract the worse of the extracted and remaining method-body LCOM values from the original value. This evaluates both resulting parts rather than only the extracted fragment. |

### 6.12 绝对阈值、相对阈值与分析总体

- 绝对阈值：MLOC>30、CLOC>500、CC>10。跨项目易复用，但数字需要语境。
- 相对阈值：均值、标准差、Q1。适应当前样本，但会受输入目录影响。
- `high(x)=mean(x)+std(x)` 是课件附录中部分规则使用的定义。

当前两个 RefactoringTool 的引擎都是**先对加载的全部类型计算度量并检测，再按 ignore-tests 过滤报告**。因此在该版本里，`-it` 的直接作用是报告范围，不能未经检查就声称它也将测试从统计总体中移除。若要比较重构前后相对阈值，必须固定输入与统计范围。

<a id="smells"></a>
## 7. 七种核心异味：从指标到检测器

来源：[S11] 第 4—39 页；[S15] 第 8 页；代码：[R-DETECTORS]。

### 7.0 英文原文与作答表达 / Original English and exam wording

左列帮助识别概念；中列为 **Original wording**；右列为 **Exam-ready wording（paraphrase）**。

| Concept / 题干关键词 | Original wording — 核对过的原文 | Exam-ready wording — 整理表达 |
| --- | --- | --- |
| Detection strategy | “Detection = metrics + thresholds + logic” — [S11], PDF p. 7 | A metric-based detector evaluates a Boolean rule over measurements and thresholds to flag candidates. |
| Long Method | “MLOC > avg(MLOC) AND MLOC > 30” — [S11], PDF p. 8 | The method is flagged only if it exceeds both the project average method size and 30 lines under the tool's counting rules. |
| Lazy Class | “CLOC < Q1(CLOC)” — [S11], PDF p. 8 | The detector flags classes below the first quartile of class size; small size alone does not establish that the class lacks value. |
| Complex Class — course rule | “any method with CC > 10” — [S11], PDF p. 8 | One method above the course threshold is enough to flag the containing class; the current team implementation instead uses 8. |
| God Class | “CLOC > 500 AND TCC < avg(TCC)” — [S11], PDF p. 8 | The course detector combines large size with below-average cohesion; it does not implement every published God Class strategy. |
| Feature Envy | “A method that seems more interested in a class other than the one it actually is in.” — [S11], PDF p. 27 | Feature Envy suggests misplaced responsibility; extract the envious fragment first if the entire method should not move. |
| Message Chain | “MaxCallChain > 3” — [S11], PDF p. 8 | The detector checks receiver-chain length and can flag fluent APIs even when they do not expose a navigation structure. |
| Shotgun Surgery | “ChangingMethods > 8 AND ChangingClasses > 6” — [S11], PDF p. 8 | The fan-in rule flags a called method whose change could affect many caller methods spread across many classes. |
| Shotgun vs divergent | “Shotgun Surgery: one change → many classes. Divergent Change: one class → many changes.” — [S11], PDF p. 33 | Shotgun Surgery scatters one reason to change; Divergent Change concentrates multiple reasons to change in one class. |

**English answer model（整理，非逐字原文）**

> The detector reports a candidate, not a design verdict. I would inspect the flagged code, account for unresolved bindings and false positives, and select a transformation based on the actual responsibility problem. Afterward I would rerun the detector under the same measurement conditions and verify behavior separately.

### 7.1 Metrics、smells、design flaws

| 概念 | 回答 | 示例 |
| --- | --- | --- |
| Metric | 数量或结构特征是什么？ | MLOC=120、CC=18 |
| Smell | 哪种可疑形状值得检查？ | Long Method、Feature Envy |
| Design flaw | 责任、依赖或抽象为什么不合适？ | Controller 混合 HTTP、规则和持久化，违反 SoC / SRP |

Smell 是症状，可以有误报，也可能在特定上下文合理。它不等于 bug，也不自动指定唯一重构。

### 7.2 核心检测规则表

下面与当前 `RefactoringTool_Course` 的七个注册检测器对应；比较符均有意义。

| Smell | 层次 | 课程工具规则 | 典型改进方向 |
| --- | --- | --- | --- |
| Long Method | Method | MLOC > avg(MLOC) **AND** MLOC > 30 | Extract Method |
| Lazy Class | Class | CLOC < Q1(CLOC) | Inline Class / Collapse Hierarchy，先确认职责价值 |
| Complex Class | Class | 存在方法 CC > 10 | Extract Method 后重新度量所有受影响方法 |
| God Class | Class | CLOC > 500 **AND** TCC < avg(TCC) | 分离内聚职责 / Extract Class |
| Feature Envy | Method | 对某个外部类的调用数 > own 调用数；实现另有 own=0 分支 | Move；部分 envy 时先 Extract |
| Message Chain | Method | MaxCallChain > 3 | Hide Delegate；将末端行为向下移动 |
| Shotgun Surgery | Method | ChangingMethods > 8 **AND** ChangingClasses > 6 | 将同一变化原因的分散逻辑聚拢 |

边界：CC=10 不触发该 ComplexClass；MLOC=30 不触发 LongMethod；链长=3 不触发 MessageChain；CM=8 或 ChangingClasses=6 都不满足 Shotgun 规则。

### 7.3 Long Method 与 Lazy Class

LongMethod 同时有相对与绝对门槛：MLOC=35、项目平均=40 时不会触发；MLOC=29、平均=10 时也不会触发。

LazyClass 的 Q1 规则只说明它小于当前分布的第一四分位数，并不证明它“没用”。DTO、接口、异常等本来可能很小；严格 `<`、样本量和并列值也意味着触发比例不一定恰好 25%。

### 7.4 Complex Class 与 God Class

- Complex Class 可能只有一个特别复杂的方法，与类是否巨大无必然关系。
- God Class 的课程工具是“规模 + 低于平均内聚性”的代理规则。
- Lanza & Marinescu 的另一种 God Class 策略涉及 ATFD、WMC 和低 TCC，**不是当前七检测器版本的同一个公式**。
- 一个 243 行的胖控制器可能确有设计问题，但 CLOC<500，不满足该 GodClass 检测器。

这说明“没报 GodClass”和“设计合理”是两回事。

### 7.5 Feature Envy 的真实计数

当前 Course visitor：

1. 解析 method binding；无法解析的调用跳过。
2. 调用声明在以 `java` 开头的类型中时跳过。
3. 显式 receiver 的实例调用通常归到 receiver 的静态类型。
4. 无 receiver 调用、static 调用通常按声明类型归组。
5. 以源方法声明类为 own，逐个比较其他类计数。

例：

```text
own=2, Rental=5, Movie=1
→ Rental 触发；Movie 不触发。

own=0, Rental=1
→ 也可能触发，即使只是合理委托。
```

这是**语法调用点计数**，不是运行时执行次数，也不是 ATFD 字段 / getter 访问检测。它不理解每次调用的业务重要性。

同一个方法可能对多个类产生多个 smell 记录。自动 Move 的目标还必须是可编辑的源类型，不能把方法移进 JDK 或只有 jar 的第三方类型。

### 7.6 Message Chain 与 Law of Demeter

危险来源是客户端了解过多导航结构：`order.getCustomer().getAddress().getZipCode()`。

可能改成 `order.shippingZip()`，或将使用地址信息的责任移动到合适对象。不能一律为每层 getter 增加转发方法，否则会产生无意义中间人。

工具只看 receiver chain 长度：

- `a().b().c().d()` 的长度为 4，触发。
- `each.getMovie().getPriceCode()` 长度为 2，不触发，但概念上仍可能泄漏导航结构。
- fluent builder 的 `.append().append().append().append()` 也可能触发，属于语义上需要人工复核的候选。

### 7.7 Shotgun Surgery 与 Divergent Change

```text
Shotgun Surgery: 一个变化原因 → 多个类都要修改
Divergent Change: 一个类 → 因多个不同原因不断修改
```

Shotgun 的 fan-in 只是风险代理：一个稳定、设计良好的公共方法有很多调用者也很正常。Divergent Change 需要看职责与变更历史；当前核心工具没有专门的 DivergentChange 检测器。

### 7.8 为什么“低 smell 数量”不等于好设计

- 缺依赖 classpath 时，未解析调用使 coupling 被低估。
- 为压低指标而生成大量 wrapper，可能转移而非消除问题。
- 相对阈值变化会影响结果，即使目标代码没变。
- 框架、生成代码、DTO、fluent API 的形状不同。
- 目标 smell 消失不代表编译、权限、异常、持久化语义保持。

### 7.9 课件附录与本地版本差异

[S11] 附录还介绍 Brain Method、Spaghetti Code、Long Parameter List、Refused Bequest、Dispersed / Intensive Coupling 等；部分在课件所用扩展分支启用，Brain Class / Speculative Generality 则被标记为关闭。

**本次核对的 Course 代码仅注册上述七种核心 smell**。不能把课件扩展分支列出的检测器数量、demo 统计或阈值，直接当作当前本地代码运行结果。

附录理解重点：Brain Method 结合规模、复杂度、嵌套和变量数量；Long Parameter List 结合参数数与总体均值；Dispersed / Intensive Coupling 区分依赖分散到许多类还是集中在少数类。除非题目指定附录版本，不要用它们替代核心七规则。

<a id="tool"></a>
## 8. RefactoringTool：AST、模块、数据流与代码入口

来源：[S05]、[S11] 第 9 页；[R-README]、[R-ENGINE]；补充团队实现：[F-README]、[F-ENGINE]。

### 8.0 英文原文与作答表达 / Original English and exam wording

左列帮助识别概念；中列为 **Original wording**；右列为 **Exam-ready wording（paraphrase）**。

| Concept / 题干关键词 | Original wording — 核对过的原文 | Exam-ready wording — 整理表达 |
| --- | --- | --- |
| Course repository scope | “The tool detects code smells, calculates metrics, and generates both JSON and HTML reports.” — [R-README], repo text | The course tool parses source, computes measurements, applies detectors, and produces reports. |
| Report filtering | “Exclude test classes from reports (default: include tests)” — [R-README], repo text | The ignore-tests option controls report inclusion; its effect on statistical populations must be checked in the engine. |
| Current CLI integration | “`RefactoringEngine` (the existing entry point) calls `RefactoringDriver` when `-refactor` is given.” — [F-README], repo text | In the current team version, enabling refactor invokes the driver; the default command remains analysis-only. |
| Fresh AST for every step | “Each step parses the source on disk again, detects the target smells, picks one method, and lets a workflow change it on disk.” — [F-DRIVER], repo text | The driver reparses after edits so that candidate locations and bindings refer to the current source version. |

**English answer model（整理，非逐字原文）**

> AST nodes represent syntactic structure, whereas bindings identify the declarations referenced by names and calls. This distinction is essential for overloaded methods, inheritance, shadowed fields, and type-aware transformations. Missing bindings are an analysis limitation rather than proof that no dependency exists.

### 8.1 本次实际读取的两个版本

| 目录 | 本次读取的 HEAD | 内容与范围 |
| --- | --- | --- |
| `D:/IDEA/JAVA-project/RefactoringTool_Course` | `f3d6006` | 课程检测器、度量、JSON / HTML 报告；有未跟踪 output.json |
| `D:/IDEA/JAVA-project/F26-Team2-RefactoringTool` | `9a4bfaa`（英文补充时复核） | 本地补充团队仓库，含 Extract / Move / driver 与 LLM 命名；存在用户已有的 example / test 修改，本文未改动 |

本文仅阅读第二个仓库作为团队实现补充，没有修改它。**Course 引擎仍用于检测与报告；当前团队引擎已在启用 `-r` / `--refactor` 时调用 `RefactoringDriver`，就地变换输入源码，再重新生成检测报告。** 不带该选项仍只检测。早先团队 `3c8a175` 快照尚未接入 driver，不能将那个阶段的结论继续用于当前版本。

### 8.2 从源码到报告的数据流

```mermaid
flowchart TD
    CLI[ToolParameters: src / out 等] --> FIND[JavaFilesFinder]
    FIND --> LOAD[SourceFilesLoader + JDT ASTParser]
    LOAD --> RES[SourceFile / Type / Method]
    RES --> MET[TypeMetricValueCollector / MethodMetricValueCollector]
    MET --> CALC[MetricValueCalculator + ASTVisitor]
    CALC --> AGG[AggregateMetricValues]
    MET --> DET[MethodLevel / ClassLevelSmellDetector]
    AGG --> DET
    DET --> FIL[报告范围过滤]
    FIL --> JSON[JSON]
    FIL --> HTML[HTML]
```

方法级分析先于类级 smell 检测；ComplexClass 才能读取已算出的 method CC。度量收集与依赖图构建的顺序会直接影响检测结果。

### 8.3 模块职责

| 模块 | 主要职责 | 复习时要问 |
| --- | --- | --- |
| `resources.loader` | 查找 Java 文件、解析为 CompilationUnit | source root 与 classpath 是否完整？ |
| `resources` | 用 Type / Method 包装源码实体、绑定与度量 | 节点对应哪一份源码版本？ |
| `ast.visitors` | 收集节点、字段、调用和控制结构 | 遍历范围是否混入内部类？ |
| `metrics` | 注册并执行 calculator | 统计的是哪些实体？ |
| `AggregateMetricValues` | 聚合均值、四分位数等 | 是否重置？是否重复计入？ |
| `graph.CallGraph` | 保存 caller → callee 关系 | 去重、未解析绑定、库过滤如何处理？ |
| `smells` | 对度量与调用信息应用检测规则 | 阈值与 AND / OR 是否准确？ |
| `filter` / output | 选择与展示报告内容 | 是否漏掉只有方法级 smell 的类？ |
| 团队 `refactoring` | 候选、验证、排序、命名、改写与协调 | 是否完成了从分析到源码变换的闭环？ |

### 8.4 AST 与 bindings 的区别

AST 告诉我们“这里有一个调用表达式”，binding 告诉我们“它调用的是哪一个声明”。

```java
class A { void save(String value) {} }
class B { void save(int value) {} }
```

按文本替换 `save` 会混淆两个 API；按 `IMethodBinding` 可以区分声明类型、参数、重载。字段遮蔽、静态导入、继承方法也需要绑定推理。

未解析绑定可能来自 classpath、source root、Java 版本或代码本身错误。它不等于“没有耦合”，自动变换应拒绝或明确降级处理。

### 8.5 命令的正确理解

以下是源码 / README 提供的调用方式，**本次没有执行**：

```powershell
# 在对应 RefactoringTool 仓库根目录执行；Windows 使用 gradlew.bat
.\gradlew.bat run --args="-out output.json -src src/test/java/cmu/detector/dummy"
.\gradlew.bat run --args="-out output.json -src <source-folder> -it -os"
```

- `-it`：报告中忽略测试类；统计总体的限制见 6.12。
- `-os`：仅报告有 smell 的类 / 方法；方法级 smell 也应使所属类被保留。
- 团队版本另有 `-cp` / `--classpath`，用于补充依赖 jar。
- 当前团队版另有 `-r` / `--refactor` 和 `-ms` / `--max-steps`（默认 10）。启用重构会改写输入源码；应对准备好的示例副本执行。本次仅阅读这些选项，未运行变换。
- 部分课件命令使用 `-sf`，当前这两份代码的输出参数是 `-out`。复现时按对应 `ToolParameters`，不要混用版本。

当前团队 CLI 调用形状（参数来自 [F-PARAMS]，这里展示，不执行）：

```powershell
.\gradlew.bat run --args="-r -src <production-source-copy> -out build/reports/review.json -ms 10"
```

`RefactoringDriver` [F-DRIVER] 会逐轮重新解析，先尝试 Feature Envy，再处理 Complex Class。其自动处理规则还要求目标是生产源码中的类、至少有 2 次对该类的调用，并跳过 static 方法 / 构造器；这比第 7 章 Course 核心 detector 的单次外部调用触发条件更严格。测试类不作为改写对象，报告保留步骤、指标、候选与停止原因；本次没有重跑这些流程或验收其运行结果。

### 8.6 架构扩展题如何回答

新增 metric：实现 calculator → 注册到适当 collector → 验证正确层次与边界 → 报告显示。

新增 smell：明确规则和输入 → 实现 detector → 在 method / class composite 注册 → 验证触发与不触发的边界。

新增 refactoring：不能只在 detector 中拼字符串替换；应由独立的候选分析、前置条件、改写、重新解析和验证组件完成。这样检测可以解释“哪里可疑”，变换组件可以解释“为什么可安全修改”。

<a id="semi"></a>
## 9. SEMI、Extract / Move 与自动重构安全性

来源：[S09] 第 28—73 页；[G-PAPER] §3；[G-HEURISTICS]；[G-SPEC]；团队实现 [F-FINDER]、[F-RANKER]、[F-EXTRACT]、[F-COMPLEX]、[F-ENVY]、[F-MOVER]。

### 9.0 英文原文与作答表达 / Original English and exam wording

左列帮助识别概念；中列为 **Original wording**；右列为 **Exam-ready wording（paraphrase）**。

| Concept / 题干关键词 | Original wording — 核对过的原文 | Exam-ready wording — 整理表达 |
| --- | --- | --- |
| Heuristic question | “Which lines to extract? Where to move?” — [S09], PDF p. 13 | Heuristics propose a cohesive extraction boundary and a suitable destination, but safety preconditions still decide applicability. |
| Functional relevance | “Clustering based on the functional relevance of code statements” — [S09], PDF p. 35 | SEMI generates candidate fragments by relating statements through variables and method calls, then groups and ranks the candidates. |
| Secondary benefit | “Secondary measure of benefit: method size (in number of statements)” — [S09], PDF p. 59 | When primary cohesion benefits are sufficiently close, the implementation uses fragment size and then source order to break ties. |
| Smell-specific validation | “A high cohesion benefit does not by itself establish that a target smell is resolved.” — [G-SPEC], project specification | A cohesion ranking must be followed by a smell-specific assessment and reanalysis of the transformed methods. |
| Source freshness | “Reanalyze the modified source before choosing another transformation; do not reuse stale source locations or bindings.” — [G-SPEC], project specification | Every candidate is valid only for its source version; edits require fresh locations, bindings, and measurements. |
| Transformation required | “A list of recommendations alone does not satisfy the project requirements.” — [G-SPEC], project specification | The tool must apply the selected transformation to source code, repair dependencies, and provide verification evidence. |
| Whole-method fallback — current repo | “When extract has no fragment to take out of a method with feature envy, the whole method moves instead.” — [F-ENVY], repo text | The current workflow may move the whole method directly when no fragment is eligible; its result distinguishes that case from extraction. |

**English answer model（整理，非逐字原文）**

> SEMI first identifies functionally related statement ranges, validates complete boundaries and data flow, and removes duplicates. It then groups similar overlapping candidates and ranks them by cohesion benefit. The workflow must also check that the target smell improves, repair references, reparse the result, and stop when no supported beneficial step remains.

### 9.1 项目要求是 locate → suggest/apply → analyze

1. Locate：AST、度量和检测器识别 Complex Class / Feature Envy。
2. Suggest / Apply：启发式选择片段、命名、目标类，并实际变换源码。
3. Analyze：重新解析与检测，检查 smell 是否仍在，并编译、运行原有测试。

确定性算法可以实现启发式；“确定地得到同一个建议”不表示“建议必定正确”。候选质量、可变换性与行为正确性是不同问题。

### 9.2 SEMI 的目标与两个阶段

SEMI：SRP-based Extract Method Identification。用变量与方法调用的功能相关性，寻找服务于同一责任的语句群。

| 阶段 | 输入 | 工作 | 输出 |
| --- | --- | --- | --- |
| Phase 1 | 方法语句及依赖 | 建索引、渐增距离聚类、重叠合并、去重与合法性检查 | 可抽取候选 |
| Phase 2 | 多个有效候选 | 按大小与重叠程度分组，计算 benefit，选 primary 和 alternatives | 有解释的排序建议 |

不能只枚举任意连续区间，就声称完整实现功能相关性方法；也不能只做 Phase 1 而漏掉要求的分组排序。

### 9.3 初始化：statement dependency index

为每条语句记录访问的变量、调用的方法。课件的矩阵是：行表示变量 / 调用，列表示源码行；团队实现主要使用 AST 语句索引，避免把物理换行误当语义单位。

推演：

| 语句 | 变量 / 调用 |
| --- | --- |
| S1：`int x = input + 1;` | x、input |
| S2：`x *= rate;` | x、rate |
| S3：`String title = movie.title();` | title、movie、title() |
| S4：`print(title);` | title、print() |
| S5：`save(x);` | x、save() |

S1/S2/S5 围绕 x，S3/S4 围绕 title，提示两个责任。**它们不一定都能原样组成一个可抽取的连续片段**：抽取不能随意移动不相邻语句，也不能打乱执行顺序。

条件和 else 等结构可能隐含条件变量依赖；同名变量必须按 binding 区分，不然不同 scope 的 `i` 会被错误聚类。

### 9.4 Phase 1：progressive distance 与 merge

```text
建立 statement ↔ variables / calls 索引
for step = 1 ... method size − 1:
    找出在该距离下功能相关的语句，形成范围
    合并重叠范围，并保留原候选作为替代
去重
检查完整语句、控制流、作用域、输入输出等
```

课件例子：`[2,8]` 与 `[4,11]` 相交，可以形成 `[2,11]`；原两个范围仍可能有用，不能只留下最大的合并结果。

当前团队实现还补出 control block 的完整结束范围，例如把 switch 最后的 break 纳入候选，防止仅依赖相关语句聚类时永远漏掉该块的闭合语句。

**Phase 1 合并**是扩充候选范围；**Phase 2 分组**是减少语义接近的重复建议。这两个操作目的不同。

### 9.5 合法候选：先安全，再排名

至少检查：

- 是否由同一个 block 中连续、完整的 sibling statements 组成。
- 是否切断 if / else、循环、switch / case、try 等控制结构。
- break / continue 的目标是否仍在提取片段内。
- return / throw / checked exception 是否改变控制或异常传播。
- 哪些局部变量是输入、哪些值必须流回调用方。
- 局部变量作用域、声明顺序、shadowing、泛型与类型可表示性。
- `this`、字段、同步锁、资源关闭和副作用顺序是否保持。

当前团队 validator 采取保守策略：拒绝构造器 / 泛型方法、某些嵌套声明、return / continue / yield / throw 等控制转移，以及需要额外分析的 checked exception；对 break 会判断目标是否处于完整片段内。这些是**实现支持范围**，不是“这些 Java 语法在理论上永远不能 Extract”。

### 9.6 Phase 2：分组公式

论文 §3.2 及团队 ranker 使用如下基本思路，默认阈值 0.2、0.1、0.01：

```text
SizeDifference(A,B) = |size(A)−size(B)| / min(size(A),size(B))
Overlap(A,B) = |statements(A) ∩ statements(B)| / max(size(A),size(B))

大小足够接近，并且有足够重叠 → 可以分入同一建议组。
```

团队代码判断 `SizeDifference ≤ 0.2` 且 `Overlap ≥ 0.1`，大小单位是被索引的语句，而不是简单的文件行数。

例：A 有 10 条，B 有 12 条，公共语句 8 条：

```text
SizeDifference = 2/10 = 0.2
Overlap = 8/12 ≈ 0.667
→ 按当前实现满足分组条件。
```

论文文字提到“重叠较多”，但其默认 min_overlap=0.1；记忆时以实际参数和公式为准，不凭措辞猜更高阈值。

### 9.7 计算 cohesion benefit

SEMI 的 method-body LCOM2 在团队实现中是：

```text
L = max(0, 不相关语句对数 − 相关语句对数)

Benefit = L(original) − max(L(extracted), L(remaining))
```

选择 max 的原因是同时关注两部分中较差的一方，避免抽出一个很内聚的方法，却留下更糟的主体。团队 ranker 用输入 / 输出构造一个近似调用语句，参与 remaining 的相关性估计。

推演：

| 候选 | 原方法 L | 抽出部分 L | 剩余部分 L | Benefit |
| --- | --- | --- | --- | --- |
| A | 40 | 3 | 15 | 25 |
| B | 40 | 0 | 28 | 12 |

A 优于 B，因为变换后最差一部分的内聚缺失更低。只看 extracted=0 会误选 B。

注意论文 / 课件数字示例有已提示的笔误；理解公式、自己重算，不背未经复核的示例表格。

### 9.8 primary、alternatives 与 tie-break

先比较 primary benefit；若标准化差异小于 0.01，再用 size 作为 secondary measure。

团队代码使用绝对值保护：

```text
difference = |benefitA−benefitB| / max(|benefitA|, |benefitB|)
```

两者都为 0 时视为接近。差异显著则 benefit 大者优先；接近时 size 大者优先；完全相同则源码起始位置作为确定性 tie-break。

分组只是把相近建议放一起，不是将所有 alternatives 一次性全部应用。先尝试 primary，不支持或不适合时仍可尝试 alternatives。

### 9.9 cohesion benefit 不保证 Complex Class 被解决

团队 `ComplexClassCandidateEvaluator` 额外预测：

```text
beforeCC = 原方法 CC
d = 被提取片段的决策数量
remainingCC = beforeCC − d
extractedCC = 1 + d

beneficial ⇔ beforeCC 超阈值，并且 max(remainingCC,extractedCC) < beforeCC
```

把全部 14 个决策从 CC=15 的方法搬进新方法，会得到 remaining=1、extracted=15。原方法短了，目标类仍有 CC=15，不能说解决 Complex Class。

当前 `ComplexClassWorkflow` 每次写入后重新加载整个目标类，检查新旧方法、最大复杂度及停止条件。阈值来自团队仓库的 `Thresholds.COMPLEX_METHOD_CC`，当前为 **8**，见 [F-THRESHOLDS]。

当前团队协调层会优先尝试预测能使两个方法都降至阈值以内的候选；否则比较预测的最坏复杂度，再结合 SEMI 顺序。不能把“单纯按 cohesion benefit 的首位候选”当作完整的 Complex Class 选择策略。

**版本差异**：[G-SPEC] 要求初始可配置阈值为 8；Course 检测器与期末课件使用 10，当前团队版本使用 8，初始数值与规格一致。团队 workflow 因而对 CC=9 的方法也会继续处理；按 Course 规则它不触发。是否能由使用者配置，还需核对配置入口，不能仅从一个常量值推断。

### 9.10 Feature Envy：从 Extract 到 Move

推荐的数据交接应包括：

- 新方法身份：声明类、方法名、参数类型。
- 改写后的 source text。
- 对应新源码重新解析得到的 AST / bindings。
- 可编辑目标类与外部依赖证据。
- 当前源码版本标识或一致性检查。

团队 `ExtractMethodController.extractForFeatureEnvy()` 使用 preview，在内存中生成改写文本及新 AST，定位新方法并形成 `FeatureEnvyExtraction`。它不会直接把这一条 Feature Envy 变换写到磁盘。

`FeatureEnvyWorkflow` 尝试候选并调用 mover；若没有符合 Extract 条件的片段，但整方法具有 Feature Envy，则还会尝试直接 Move Method。它返回 `changedFiles`；直接移动时 `extraction` 可为 null，`movedDirectly()` 为真。**调用者负责写入并重新解析，才可以开始下一轮；当前 CLI 的 RefactoringDriver 已承担这项职责。** `moved()` 只表示提取方法或原方法离开原类，不自动证明目标一定是 Movie，也不证明 smell 已完全消失。

### 9.11 Move 目标：启发式必须结合业务目标

团队 mover 沿符合 envy 条件的最长调用链逐步移动，并用受影响类的平均 CohCoup 评估是否继续：

```text
FeatureEnvyScore = Σ max(0, calls(other) − calls(own))
Cohesion = TCC + (1 − max(0, class-level LCOM2))
CouplingPenalty = envy / (envy + methodCount)  // envy=0 时取 0
CohCoup = Cohesion − CouplingPenalty
```

当前每步若评分下降超过 0.3 则停止，允许小幅下降。这是团队设计的启发式，不是一般理论定理，也不是“总选择全局最优终点”。

此外还需修复 receiver、参数、字段引用、可见性、imports 与调用者，并检查新源码错误。对 Movie 例子，最终仍需依据 source diff 验证 amount 真正进入 Movie。

### 9.12 多输出与支持边界

当前 Extract rewriter 有为多个输出生成载体的实现；但是 Feature Envy candidate evaluator 显式拒绝输出多于一个的候选，因为当前 Move 路径最多接受一个输出。

这是**组件组合后的能力边界**：Extract 单独支持某种片段，不代表 Extract→Move 组合也支持。规格要求说明支持和拒绝情况，而不是把局限隐藏为“没有候选”。

### 9.13 命名：LLM 只负责提出名字

规格要求：本地运行模型；输入片段、参数、返回类型及上下文；输出有意义的 lowerCamelCase Java 方法名；校验标识符、关键字与签名冲突；故障时有说明过的 fallback。仅有 fallback 不满足本地 LLM 集成要求。

团队实现包含 `LlmExtractMethodNamer`，通过本地客户端建议方法名，可由环境变量启用；当前会发送片段及源方法 / 类、参数和返回值上下文，处理与当前类 / 父类方法名冲突。deterministic fallback 形如 `sourceMethodNamePart`，冲突时追加数字。是否真的调用了本地模型，需要运行证据，不能从类名或固定命名回调测试推断。

源码合法性、数据流分析和语义验证仍由工具负责。一个好听的名称不能使非法 Extract 合法。

### 9.14 为什么必须重新解析与终止保护

第一次变换后，行号、字符偏移、AST、方法绑定和调用关系都可能变化。复用旧 candidate 可能编辑错误位置或引用错误声明。

可用终止条件：smell resolved、没有合法候选、没有收益、出现重复源码状态、达到最大迭代次数。当前 ComplexClassWorkflow 记录类内停止原因；FeatureEnvyWorkflow 一次处理一个方法的片段或整方法，当前全项目循环由 RefactoringDriver 提供，并记录剩余目标 smell 与停止原因。

本项目能证明什么，应分层描述：**候选生成存在 → 单步改写可用 → workflow 能串联 → CLI 能触发 → 两个必需例子可重复 clean build/test**。不能跳级推断。

<a id="database"></a>
## 10. TicketNoobie 数据库：范式、历史数据、Flyway

来源：[S08]；[T-FLAWS]；代码：[T-V1]、[T-V3]、[T-ROLES]。

### 10.0 英文原文与作答表达 / Original English and exam wording

左列帮助识别概念；中列为 **Original wording**；右列为 **Exam-ready wording（paraphrase）**。

| Concept / 题干关键词 | Original wording — 核对过的原文 | Exam-ready wording — 整理表达 |
| --- | --- | --- |
| Preserve information | “Database refactoring must also preserve existing information and its meaning.” — [S08], PDF p. 17 | A database transformation must preserve facts and their semantics as well as application behavior. |
| Role flags | “Multiple true flags may be valid if users can hold multiple roles.” — [S08], PDF p. 9 | Boolean role flags are atomic values; their main issue here is modeling and extensibility, not an automatic first-normal-form violation. |
| Surrogate key | “A surrogate key alone does not violate 2NF.” — [S08], PDF p. 12 | A surrogate identifier does not enforce the business uniqueness of an order/tier pair; add a suitable unique constraint if required. |
| Fresh install vs migration | “Changing CREATE TABLE fixes a fresh install. It does not migrate an existing database.” — [S08], PDF p. 17 | Existing installations need a forward migration that transforms and verifies their current data. |
| Expand | “add new structures while keeping old readers working.” — [S08], PDF p. 19 | Expand introduces compatible structures before readers and writers switch. |
| Contract | “remove old structures after every consumer has switched.” — [S08], PDF p. 19 | Contract removes obsolete structures only after all old consumers and writes have been retired. |
| Flyway history | “Applied versioned scripts stay unchanged. New changes get new versions.” — [S08], PDF p. 21 | Keep applied migration history stable and add a new version for subsequent schema changes. |
| Rollback limitation | “A history table does not provide automatic rollback.” — [S08], PDF p. 34 | Migration recovery requires a tested restore or forward fix, particularly where MySQL DDL can commit implicitly. |

**English answer model（整理，非逐字原文）**

> I would determine which facts are current and which are intentional historical snapshots, then expand the schema, backfill and verify data, switch consumers, and contract the old representation. Verification must cover both a fresh installation and an upgrade of a populated database, including identities, quantities, relationships, and API compatibility.

### 10.1 先建立关系模型

```text
users ──组织──> events ──包含──> ticket_tiers
users ──拥有──> carts ──引用──> ticket_tiers
users ──下单──> orders ──包含──> order_items ──引用──> ticket_tiers
orders <── payments
events ──归类──> event_categories
```

关键业务约束：票档属于一个活动；库存不能超卖；购买行要对应订单的活动；订单与支付状态配套；退款只恢复一次库存。

### 10.2 Functional Dependency：从业务规则出发

`X → Y`：同一个 X 值决定唯一 Y 值。

```text
event_id → current title, current event_date
tier_id → event_id, tier_name, price
(order_id,tier_id) → quantity   // 假设每订单每票档一行
```

函数依赖来自业务语义，不是“当前样本恰好没出现冲突”。历史 snapshot 与当前事实也可能有不同决定因素。

### 10.3 范式的准确表述

| 范式 | 要点 | 课程例子 |
| --- | --- | --- |
| 1NF | 各属性保存关系模型下的单值，避免一个单元格混装角色列表 | 不用逗号字符串保存角色集合 |
| 2NF | 在 1NF 基础上，非主属性不存在对候选键真子集的部分依赖 | 键为 (order_id,tier_id) 时，tier_name 只依赖 tier_id |
| 3NF | 对每个非平凡 FD X→A，X 是超键或 A 是主属性 | 票档表重复由 event_id 决定的当前活动事实 |
| BCNF | 每个非平凡 FD 的决定因素都是超键 | 比 3NF 更严格的依赖要求 |

“无不当传递依赖”是本课理解 3NF 的常用简化。涉及多个候选键时，优先使用正式条件，而非只围绕所选主键判断。

### 10.4 Flaw 1A：role flags 的问题不是“布尔值不原子”

旧结构：`is_admin / is_organizer / is_normal_user`。

问题是新增角色要加列、改代码和接口映射，权限知识跨层分散；全 false、多 true 的含义需要业务政策。

**准确辨析**：三个 Boolean 都是单值，不因此自动违反 1NF；允许用户多角色时，多 true 也不自动矛盾。早期 DOCX 与 V1 注释将其笼统标作 1NF / 3NF 违反，新版 [S08] 第 8—10 页已经修正。

多角色可用 role catalog + membership：

```text
roles(name PK)
user_roles(user_id, role, PK(user_id,role))
```

本地 User Service V3 的确使用上面这一 `name / role` 结构；课件也展示过 `roles(id,name)` + `role_id` 的设计，两者都能表达角色目录。若业务严格只允许一个角色，单个 `users.role_id` 可能更简单。

### 10.5 Flaw 1B：ticket_tiers 重复 event_title / event_date

依赖链：

```text
tier_id → event_id → event_title,event_date
```

一个活动多个票档重复当前事实，造成更新不一致。规范化后活动事实归 events，ticket_tiers 保留 event_id、票档名、价格与库存。

```sql
SELECT tt.id, tt.tier_name, tt.price,
       e.title AS event_title, e.event_date
FROM ticket_tiers tt
JOIN events e ON e.id = tt.event_id;
```

内部改为 join，不代表公开 JSON 必须删掉 eventTitle / eventDate。通过映射保持 API 形状，才能把数据库重构与接口破坏分开。

三类异常：更新活动时间要改多行；若事实与票档混为一个实体，可能无法单独插入活动；删除最后一个票档可能丢掉活动事实。在 TicketNoobie 已有独立 events 表的语境里，最直接的问题是重复副本与权威来源不清，不应声称删最后票档必然删掉当前 events 行。

### 10.6 Redundancy 还是 snapshot

- “当前活动名称”应跟随 events 更新。
- “购买时承诺的名称 / 时间 / 价格”可以是不可变历史快照。

快照必须有明确语义、捕获时机和更新政策。不能为了规范化删除历史事实，也不能把无控制的复制都称为 snapshot。

特别是 A5 当前契约保留部分 live metadata / live price 展示语义；将它悄悄改成购买价快照，会改变既有行为。需要另外规格化后才能做。

### 10.7 Flaw 1C：order_items 缺业务唯一性

`id` 自增主键本身不违反 2NF。真正问题是：若业务要求一个订单内同票档只出现一行，现有表缺少 `(order_id,ticket_tier_id)` 唯一约束。

可选：保留 id 并加 UNIQUE；或采用复合主键。前者可能更利于已有 ORM / API 身份稳定。

```sql
SELECT order_id, ticket_tier_id, COUNT(*)
FROM order_items
GROUP BY order_id, ticket_tier_id
HAVING COUNT(*) > 1;
```

先解释重复行的含义，再决定合并数量、保留分批价格或其他修复。不能在未理解业务前删除重复行，然后宣称数据迁移成功。

### 10.8 carts 冗余父引用与“FK 都存在”陷阱

V3 同时保存 `carts.event_id` 和 `ticket_tier_id`，但 tier 已决定 event。两个 FK 各自成立，不保证二者对应同一活动。

修复方式：删除可推导的 event_id，或添加可靠的业务一致性检查 / 合适约束。

[S08] 给出的历史 seed 例子：Order 13 的 event=45，item 的 tier=136 却属于 event=46；104 条种子 order item 中有 29 条不匹配。它证明：**引用完整性不等于领域关系正确。** 本地 A5 文档记录了对应的审计修复，不能把历史 seed 数字直接当当前数据库现状。

### 10.9 Cart 与 Order 是否该合表

旧 DOCX 建议用一个 item 表加 lifecycle state。新版课件指出：共享 ticket/quantity 字段并不能证明重复建模。

| Cart | Order |
| --- | --- |
| 可变购买意向 | 已确认业务事实 |
| 可频繁修改 / 删除 | 需要审计与稳定身份 |
| 加入不占库存 | 结账确认与支付结果关联 |
| 可有过期策略 | 可能需要长期留存 |

应比较统一生命周期与独立实体的复杂度。当前 A5 仍保留单体 cart 与新服务 order 的不同所有权，没有把它们合并。

### 10.10 Expand → migrate → contract

1. **Expand**：加新表 / 列，旧消费者仍能运行。
2. **Migrate**：回填，更新读写路径，验证映射与数据量，必要时管理兼容写入。
3. **Contract**：确认所有旧读写停用后，移除旧结构。

例：role flags → memberships：建表 → 为每个 true flag 回填一行 → 保证新旧读写过渡一致 → 更新 ORM / Mapper → 检查权限 → 删除 flags。

“先删列再改应用”会使旧实例启动或请求失败；“改 CREATE TABLE 就行”只解决新装库，无法迁移已有数据。

### 10.11 Flyway 的职责与限制

```text
V14__add_refunded_payment_status.sql
版本 + 双下划线 + 描述
```

`flyway_schema_history` 记录已应用版本、脚本、checksum、执行状态等。

| 操作 | 含义 | 不代表什么 |
| --- | --- | --- |
| info | 查看迁移状态 | 不检查所有业务数据正确性 |
| validate | 校验脚本与历史的一致性 | 不等于验证迁移设计合理 |
| migrate | 按版本应用待执行迁移 | 不自动决定如何回填 |

已应用 versioned migration 不应直接修改；新变更新增版本。MySQL DDL 可能隐式提交，迁移失败可能留下部分改变；schema history 不提供自动 rollback。恢复需要经过验证的备份恢复或 forward corrective migration。

每个服务数据库有自己的迁移历史；新服务从 V1 开始不与旧单体 V1 冲突。Hibernate `ddl-auto: validate` 用于校验实体与 schema，不负责替代 Flyway 迁移。

### 10.12 迁移版本号冲突要按数据库分辨

| 材料 / 数据库 | 版本含义 |
| --- | --- |
| [S08] 教学提案 V15 / V16 / V17 | 角色回填、order-item 唯一性、删除旧字段的示意方案 |
| 实际单体 V15 / V16 | 删除 carts / events / orders 对旧 users 的 FK |
| 实际 User Service V3 / V4 | 建 roles / user_roles 并回填，再移除 flags |
| 实际 A5 单体 V17—V22 | 持久化边界、身份串行化、切换、历史修复、归档与 cart 修复 |

不能把教学 proposed V15 SQL 直接套进已使用 V15 的真实数据库。版本号只在它所属的 migration history 里有意义。

### 10.13 数据库重构验证矩阵

| 维度 | 必查内容 |
| --- | --- |
| Fresh install | 从 V1 到最新版本完整成功 |
| Upgrade | 含旧业务数据的库可以升级 |
| Facts | ID、数量、金额、角色、历史关系保持 |
| Constraints | duplicates、FK、event/tier 关系、unsigned 类型匹配 |
| Compatibility | 旧新读写、ORM、DTO、公开字段与权限 |
| Recovery | 中途失败后如何检测、恢复、继续 |

只比较总行数不够：行数相同也可能把用户 ID 对错、金额变化或历史关系混淆。

<a id="architecture"></a>
## 11. TicketNoobie 架构诊断与服务边界

来源：[S06] 第 34—56 页；[S08] 第 35—39 页；[S15] 第 21—23 页；[T-DATAFLOW]。

### 11.0 英文原文与作答表达 / Original English and exam wording

左列帮助识别概念；中列为 **Original wording**；右列为 **Exam-ready wording（paraphrase）**。

| Concept / 题干关键词 | Original wording — 核对过的原文 | Exam-ready wording — 整理表达 |
| --- | --- | --- |
| Cyclic dependencies | “Components depend on each other directly or indirectly.” — [S06], PDF p. 54 | A dependency cycle prevents components from being understood, tested, or evolved independently. |
| God component | “One component accumulates unrelated responsibilities.” — [S06], PDF p. 54 | A god component mixes capabilities that have different reasons to change. |
| Unwanted dependency | “A dependency violates the intended architecture.” — [S06], PDF p. 54 | Direct inventory writes from booking bypass the intended owner and its business rules. |
| Shared persistence | “Several components read and write the same data.” — [S06], PDF p. 54 | Shared writes create hidden schema coupling and make ownership and independent evolution difficult. |
| Ambiguous ownership | “No component clearly protects a rule or entity.” — [S06], PDF p. 54 | Assign a clear owner that enforces the relevant invariants through business operations. |
| Distributed monolith | “Separate boxes may still need to change and succeed together.” — [S06], PDF p. 50 | Separating deployment units does not remove coupling if contracts, persistence, and failure behavior still require coordinated changes. |

**English answer model（整理，非逐字原文）**

> I would establish ownership and business interfaces inside the monolith before extracting a service. Order and Payment stay together because they share an atomic write, while inventory remains the authority for seats. The decomposition is justified by cohesion and guarantees, rather than by the number of service boxes.

### 11.1 原始业务与技术上下文

Attendee 浏览活动、管理 cart、付款、看历史；Organizer 管理自己的活动与票档；Admin 在 MVP 中主要具有指定用户查询能力，不应凭名称推断所有业务权限。

技术链：React/Vite → Axios HTTP/JSON → Spring Boot Controller / Service / Repository → MySQL；Flyway 管理 schema，Docker 管理部署，另有 telemetry / Prometheus 等观测设施。

**最关键业务事实：加入购物车不预留座位；最终库存检查发生在 checkout。**

### 11.2 设计 1 与设计 2 的比较

| 关注 | Design 1：较宽组件 | Design 2：较细组件 |
| --- | --- | --- |
| 用户领域 | account / auth / admin 组合 | user management 与 admin 分离 |
| 购买领域 | booking / order / payment 组合 | booking 与 order/payment 分开 |
| 首次迁移成本 | 边界较少 | 契约与额外提取较多 |
| Checkout | 更多工作可在组件内 | 更多跨组件协调 |
| 独立演进 | 大组件内部受限制 | 理论上更强，需要真正解耦 |
| 共享持久化 | 仍存在 | 仍存在 |

“图上更多盒子”不证明微服务设计更好。两方案都保留 generic CRUD service 与共享 DB，所有权和写入规则仍不清晰。

### 11.3 六类架构异味

| 异味 | 含义 | TicketNoobie 风格例子 |
| --- | --- | --- |
| Cyclic dependencies | A→B→C→A，无法独立理解 / 测试 | Booking→Inventory→Order→Booking |
| God component | 单组件堆积无关责任 | 一个组件同时管理多个独立业务能力 |
| Unwanted dependency | 越过预期边界或绕过规则 | Booking 直接更新 inventory.available |
| Feature concentration | 按本课术语，一个业务能力散布在多组件 | 改 checkout 必须触碰许多不清晰边界 |
| Shared persistence | 多组件直接读写相同数据 | 每个组件都经 CRUD 操作同一 schema |
| Ambiguous ownership | 没有明确规则 / 实体所有者 | 谁保证最后一张票不会卖两次？ |

图只可能暗示某种依赖；是否存在真实循环，需要查代码 / 调用链 / SQL。数据库也能隐藏图上看不到的依赖。

### 11.4 改进顺序

```text
明确规则和数据所有者
→ 用业务操作代替任意 CRUD
→ 单体内部先清理依赖与循环
→ 选择一个内聚能力跨进程提取
→ 定义一致性、重试、补偿和故障隔离
```

`Inventory.reserve(tier,quantity)` 表达业务意图，可以统一验证与锁；让任意组件直接更新 available_quantity 会绕开保护。

### 11.5 代码层设计缺陷如何映射

- Fat Controller：HTTP、校验、业务规则、持久化与 response assembly 混合。目标可为 Controller → Service/use case → Repository，并使用 typed DTO。
- EventInventoryController：活动与库存责任过宽，且 PATCH 行为重复。可以拆分入口并集中“允许修改哪些字段”的规则。
- Manual Map response：契约隐藏在字符串 key 与多处组装逻辑里。DTO 让类型和字段更清晰，但必须保持 JSON 形状。
- 角色硬编码跨层：角色目录可集中定义；**后端仍必须执行权限策略**，前端隐藏按钮不能替代授权。

不要只把一个大 controller 方法整体搬进同样巨大的 service，就认为职责已经清晰；应围绕 use case、规则和事务范围拆分。

### 11.6 服务边界由什么决定

综合比较：业务内聚、变化节奏、事务原子性、数据所有权、可用性和独立部署需求。

User Service 适合作为第一步：账户与认证相对内聚，其他功能多数只需可信 userId/role。

Order 与 Payment 一起提取：订单、订单行和支付完成记录需要保持一个本地原子写；拆成两个新服务会额外制造一次分布式决策。

Events / tiers / inventory / cart 暂留单体，是可解释的渐进边界。微服务数量不是优化目标。

### 11.7 Distributed monolith

如果拆分后仍共享 schema、循环调用、必须同步发布，且一个操作需要所有服务同时成功，那么只是把原有耦合放进网络，额外加入延迟与部分失败。

独立部署（deployable）也不等于可任意独立改契约（changeable）。公共路径、字段、JWT claims、内部协议都是协作契约。

<a id="user-extraction"></a>
## 12. User Service 提取：Strangler、JWT 与兼容性

来源：[S14] 第 3—13 页；[T-USER-STEPS]；代码：[T-JWT]、[T-USER-CLIENT]、[T-ROLES]。

### 12.0 英文原文与作答表达 / Original English and exam wording

左列帮助识别概念；中列为 **Original wording**；右列为 **Exam-ready wording（paraphrase）**。

| Concept / 题干关键词 | Original wording — 核对过的原文 | Exam-ready wording — 整理表达 |
| --- | --- | --- |
| JWT responsibility | “The user service issues the token; the monolith only verifies it.” — [S14], PDF p. 6 | The user service signs the JWT; later business requests use local signature and expiry verification to obtain the authenticated principal. |
| Local verification | “The monolith trusts the signature, not a call to the user service.” — [S14], PDF p. 8 | Identity checks for existing tokens no longer require a remote user lookup on every request. |
| Readable payload | “Anyone can decode and read the payload.” — [S14], PDF p. 8 | A signed JWT is not encrypted, so its claims must not contain secrets. |
| Stale claims | “Treat claims as a snapshot; re-issue the token when they change.” — [S14], PDF p. 8 | Locally verified claims can become stale after role or profile changes; revocation and refresh require an explicit policy. |
| Deployment vs contract | “Independently deployable is not independently changeable.” — [S14], PDF p. 11 | Independent deployment still requires compatibility with shared HTTP paths, DTO fields, and token contracts. |

**English answer model（整理，非逐字原文）**

> The strangler path keeps the browser-facing contract stable while the monolith proxies user operations to the new service. The user service owns user data and issues JWTs; the monolith verifies tokens locally and reads the user ID from its principal. Existing identities must be preserved, and removing cross-database foreign keys does not remove the logical business references.

### 12.1 Strangler 的实际流量路径

```mermaid
flowchart LR
    B[Browser] -->|公开 API :8080| M[Monolith / Gateway]
    M -->|auth / users HTTP| U[User Service :8081]
    U --> UD[(User DB)]
    M --> MD[(Events / Inventory / Cart DB)]
    U -.签发 JWT.-> B
    B -->|Bearer JWT| M
```

图中 JWT 在真实登录响应里仍经 gateway 返回；虚线只表达签发责任。浏览器继续使用公开单体 URL，不需要知道内部拆分。

先在旁边建立新服务并验证，再切换调用方，最后移除旧代码。这比先删除旧 UserService 再补新服务更容易保持可运行状态。

### 12.2 十个 Set 的主线

| Set | 结构变化 | 关键检查 |
| --- | --- | --- |
| 1 | 单体移至 back-end/monolith | Compose、Docker build context、配置路径 |
| 2 | 建独立 user-service、DB 与 Flyway | 服务自身能注册、登录、查询、鉴权 |
| 3 | 放松旧 users FK 耦合 | 新增 V15/V16，旧迁移不改 |
| 4 | 单体加入 UserServiceClient | URL、超时、token 与状态传播 |
| 5 | JWT principal 改为 AuthenticatedUser | id/email/role/token 的新身份载体 |
| 6 | Auth/User controller 成代理 | 公开路径与 response 保持 |
| 7 | Cart/Order/Payment 直接取 userId | 移除按 email 查询旧 user DB |
| 8 | Event 权限读 principal role | 仍检查拥有权与角色策略 |
| 9 | 删除旧 user entity/repository/service、签发逻辑 | 单体只验证，不再签发用户 token |
| 10 | User DB 内规范化 roles | DTO 兼容，权限回归 |

Set 5 的 principal 改变与依赖它的 controller 改造要协调：`authentication.getName()` 的含义可能不再是原来的 email。每步编译成功不代表中间所有运行路径都已兼容。

### 12.3 从每次查用户转为本地验证 JWT

旧流程：从 authentication 取 email → UserService 查本地 DB → 得到 userId。

新流程：

```text
User Service 登录成功，签发 token
sub = userId；claims 包含 role / email / fullName 等
↓
客户端后续请求携带 Authorization: Bearer ...
↓
单体验证签名与过期
↓
创建 AuthenticatedUser(id,email,role,token)
↓
业务 controller 从 principal 直接取得 id / role
```

不是把每次本地查询改成每次远程查询，而是消除这类请求对 User Service 在线查询的依赖。

### 12.4 JWT 的组成与信任

```text
base64url(header).base64url(payload).signature
```

- payload 可被解码读取；JWT 签名不等于加密。
- 修改 role 为 ADMIN 后，原签名不再匹配，验证必须失败。
- HMAC 中签发与验证使用共享 secret；任何持有该 key 的组件也具备生成签名的能力。
- 需要验证有效签名、期限与应用要求的其他声明，而不是仅 decode。
- 有效 token 证明身份信息可信，**不自动授予访问任何订单或活动的权限**；仍要做 owner / role 检查。

### 12.5 JWT 的收益与代价

| 方面 | 收益 | 代价 / 约束 |
| --- | --- | --- |
| 本地验证 | 减少网络与 DB 查询，降低 User Service 故障传播 | token 到期前 claims 可能陈旧 |
| 无会话状态 | 请求可由不同实例处理 | 登出 / 角色撤销不自动使旧 token 失效 |
| HMAC | 配置简单 | key 共享与轮换需协调，持钥服务均可签名 |
| 可读 payload | 方便携带身份信息 | 不能放密码或不应公开的敏感数据 |

课件讨论短有效期、刷新 / 撤销机制及非对称签名作为进一步设计选项；它们不是本次代码已经全部实现的功能。

### 12.6 代理必须保持什么

- 公开 paths、HTTP methods、字段、null 语义与错误 envelope。
- 原 caller 的 Bearer token，不能随意重签成另一个身份。
- 下游预期状态，如登录失败 401、无权 403、重复注册 409。
- 连接 / 读取超时，避免无限等待。
- 合法 response headers；不能盲目复制 hop-by-hop / framing headers。

文档中的 UserServiceClientConfig 使用 3s connect / 5s read timeout。容器内 `localhost` 是当前容器本身，应使用 Compose 服务 DNS 名访问另一个容器。

### 12.7 数据迁移与 ID

User Service 的 demo seeds 复用同样数据与顺序，以保持旧 user_id 对应。真实迁移不能依靠“碰巧插入同序”，应复制保留 ID、校验映射、冻结旧写入并切换新 owner。

跨库 FK 移除后，逻辑引用仍存在：events.organizer_id、carts.user_id 等要由可信身份与应用规则维护。**删除 FK 只是解除物理耦合，不是删除业务约束。**

旧 users 表可暂留为不再读取的历史结构，未必立即物理删除。课件少数简述称其“gone”，应区分“运行时代码不再使用”与“数据库表已经 drop”。

### 12.8 老文档需要纠正的地方

[T-USER-PLAN] 是早期计划，部分段落仍建议用 UserClient 做角色查询、只依赖 gateway 授权或稍后删除旧表。实际步骤与 [S14] 更明确：业务身份来自本地 JWT，User Service 自身也验证并授权，旧表不必立即删除。

本地 User Service 数据表允许多角色，但当前 JWT principal 暴露单个 role，角色优先级与多角色授权仍是不同层次的设计。建 membership 表并不自动把所有权限策略变成完全动态系统。

<a id="transactions"></a>
## 13. 分布式事务：2PC、Saga、Outbox 与幂等

来源：[S14] 第 14—29 页；[S15] 第 23—25 页。**本章先解释课件模型，下一章再对照 A5 代码。**

### 13.0 英文原文与作答表达 / Original English and exam wording

左列帮助识别概念；中列为 **Original wording**；右列为 **Exam-ready wording（paraphrase）**。

| Concept / 题干关键词 | Original wording — 核对过的原文 | Exam-ready wording — 整理表达 |
| --- | --- | --- |
| 2PC blocking | “Blocking: if the coordinator fails after PREPARE, participants wait in doubt.” — [S14], PDF p. 19 | Two-phase commit offers an atomic decision but can hold resources while participants wait for a failed coordinator to recover. |
| Saga | “Saga: local steps plus compensations” — [S14], PDF p. 20 | A saga coordinates local transactions and uses business compensations for completed steps that must be undone. |
| Compensation | “A new forward transaction. Others may have seen the middle state: a refund is visible.” — [S14], PDF p. 22 | Compensation does not erase history and can itself fail; it needs durable intent, idempotency, and retry. |
| Pivot | “After the pivot, every step must be retryable until it succeeds.” — [S14], PDF p. 20 | After the durable point of no return, recovery must complete the chosen outcome rather than blindly compensate it. |
| Semantic lock | “PENDING marks the order as in flight; readers and other steps respect it.” — [S14], PDF p. 22 | A semantic lock makes an intermediate business state explicit and prevents conflicting operations from treating it as final. |
| Outbox | “Write the event into the same database, in the same transaction; a relay sends it later.” — [S14], PDF p. 24 | The outbox atomically records business state and delivery intent; the relay delivers later and may retry. |
| Idempotent consumer | “Dedupe by event id, so a repeated event has no effect.” — [S14], PDF p. 24 | Commit the consumer effect and deduplication record together so duplicate delivery does not duplicate the business effect. |
| Illustration vs implementation | “Illustrative design, not the A5 solution.” — [S14], PDF p. 20 | The lecture saga is an example; the implementation must be explained from its actual states and durable decision points. |

**English answer model（整理，非逐字原文）**

> A timeout is an unknown outcome because the remote transaction may have committed before its response was lost. I would retry or query with the same operation identity and consult the durable decision. Outbox delivery is normally at-least-once, so both request handling and event consumption must be idempotent where repeated effects would be harmful.

### 13.1 拆服务究竟打破了什么

原始单体 checkout 的简化流程：

```text
mock payment validation（内存检查，无真实外部扣款）
→ 对票档 SELECT ... FOR UPDATE
→ 写订单 / 订单项 / 支付状态
→ 扣减库存
→ 清理已购买 cart
→ 一个本地事务提交
```

原本同一事务管理器可以协调同一数据库中的这些写入；库存锁保护检查与扣减之间的竞争。

ACID：

- Atomicity：事务内写入整体提交或回滚。
- Consistency：事务在约束与正确业务逻辑下保持不变量；数据库不会替你自动设计全部业务规则。
- Isolation：并发事务按照其隔离级别受到约束。
- Durability：提交后结果持久化。

**源码阅读注意**：Spring 默认的异常回滚规则、异常是否被捕获、是否显式标记 rollback-only、调用是否经过事务代理，都影响实际回滚。课件“任意异常都回滚”是概括，不能从一个 `@Transactional` 注解推出所有异常路径都已正确处理。

拆分后：orders/items/payments 在新库，inventory/cart 在旧库。HTTP 不是原本本地数据库事务的一部分，**两个服务各有本地 ACID，仍没有跨库原子提交和全局隔离。**

### 13.2 五个必会故障问题

| 场景 | 不加机制会怎样 | 需要设计什么 |
| --- | --- | --- |
| 库存已 reserve，新服务不可用 | 座位长时间占用，无订单 | 可恢复取消 / 合理的预留终止策略 |
| 支付 / 订单成功，库存确认失败 | 已付款但结果不一致 | 按决策重试确认，或在允许阶段补偿 |
| PAID commit 后进程崩溃 | 另一方没有获知结果 | 持久化后续工作与可靠传播 |
| 超时后客户端重试 | 同一购买重复执行 | stable idempotency key、持久结果与并发约束 |
| 两个买家竞争最后座位 | check-then-act 超卖 | 库存 owner 的本地原子 reserve |

每题先画时间线，标出**本地 commit 点、网络调用、响应丢失、恢复入口**。不要先背机制名称。

### 13.3 2PC 的两阶段

```text
Phase 1: PREPARE
coordinator → participants: 能否提交？
participants: 准备并保留必要资源 / 锁，投 YES / NO

Phase 2: DECISION
全部 YES → 持久化 COMMIT 决策并通知
存在 NO / 按协议决定中止 → ABORT
```

代价：

- 准备后可能跨网络等待，锁占用时间长。
- coordinator 在关键阶段故障时，参与者可能处于 in-doubt，等待恢复。
- 需要所有参与资源支持相应事务协议，如 XA；普通 HTTP 服务调用不自动成为 XA participant。
- 延迟与可用性受到参与方影响。

课件用 `99.9% × 99.9% ≈ 99.8%` 说明多方同步依赖的可用性成本；这是简化独立性假设下的示意，不是任何部署的精确 SLA。

2PC 主要提供跨参与者的原子决策；不能只看到“atomic”就认为所有读都自动线性一致、系统没有其他并发问题。课件不推荐它用于此微服务拆分，是基于阻塞、锁与资源支持的权衡，不是宣称它在理论上无法实现。

### 13.4 Saga：局部事务与补偿

Saga 将业务过程拆成本地事务序列。前面成功、后面失败时，以新的业务事务进行补偿。

课件的**教学方案**：

| 步骤 | Owner | 状态 / 工作 | 失败后的动作 |
| --- | --- | --- | --- |
| Reserve seats | Monolith inventory | 锁定、扣可用量、记录预留 | Release seats |
| Create pending order | Order+Payment | PENDING，阻止未完成订单被当成最终结果 | Cancel order |
| Charge mock payment | Order+Payment | 验证并记录 COMPLETED | Refund / 业务补偿 |
| Confirm / pivot | Inventory 与订单协调 | 确认预留并完成状态 | pivot 后重试直至成功 |

这是 [S14] 明确标注的 illustrative design。实际 A5 的状态机和 pivot 位置见第 14 章，不能按这张表逐字代替。

### 13.5 Compensation 不等于 rollback

| 回滚 | 补偿 |
| --- | --- |
| 数据库事务内取消未提交效果 | 另一个已提交的业务事务 |
| 其他事务通常未看到未提交结果 | 其他人可能已经看过中间状态 |
| 由事务引擎按机制执行 | 需要业务定义与应用实现 |
| 事务内恢复原状态 | 可能留下退款、撤销、通知等可观察历史 |

退款不会抹掉“用户曾支付”的事实，发出的邮件也不能数据库回滚。补偿本身可能失败，因此也需要持久化、重试、幂等与监控。

### 13.6 Pivot、retryable step、semantic lock

- Compensatable steps：pivot 之前，按协议可走业务撤销。
- Pivot：提交了不可随意反转的业务决策；之后主要向前完成。
- Retryable steps：pivot 后必须能够安全重试，最终完成。
- Semantic lock：用 PENDING / PROCESSING 等业务状态禁止冲突操作，把“未完成”明确暴露给读写逻辑。

Saga 通常不提供全局数据库隔离。状态检查、预留、版本、业务约束可降低风险，但不能说“加 PENDING 就重新获得完整全局 ACID”。

### 13.7 Orchestration 与 choreography

| 方面 | Orchestration | Choreography |
| --- | --- | --- |
| 下一步由谁决定 | 显式 coordinator | 各服务根据事件反应 |
| 流程可见性 | 集中，易追踪和测试 | 分散，需关联事件看全流程 |
| 耦合形状 | 参与者依赖协调协议 | 参与者依赖事件语义 |
| 主要风险 | coordinator 的持久化与可用性 | 隐式流程、循环反应、难调试 |

使用 HTTP 不代表不是 Saga；使用消息也不自动变成 choreography。关键是“谁决定下一步”，以及本地事务、补偿与恢复规则。

### 13.8 Unknown outcome：超时不等于失败

```text
Client             Service
  | --- request ---> |
  |                 | 本地 commit 成功
  | <--- response --X 响应丢失
  | timeout         |
```

客户端只能知道“没有拿到结果”，不知道服务是否执行成功。如果立刻开始第二次购买、或无条件释放库存，都可能制造重复 / 不一致。

正确方向：使用同一 operation identity 查询 / 重试；以持久化结果判断；禁止 unknown 被随意解释为 ABORT。

### 13.9 Idempotency：语义与实现

幂等指重复执行同一逻辑操作不产生额外业务效果。面向请求通常还希望回放同一结果。

一个稳健实现需要：

1. 稳定键：重试沿用同一个 key，不能每次点击都生成新 key。
2. 明确作用域：如 `(userId,key)`。
3. 数据库唯一约束与并发仲裁。
4. 请求绑定 / 指纹，防止同 key 被用于不同业务输入。
5. 持久化处理中、成功或失败决策与响应。
6. 效果与去重记录在合适的同一本地事务中提交。
7. 保留期考虑延迟请求；不能过早删除去重记录。

内存 Set、单 JVM synchronized、只查后插而无唯一约束，都不足以处理多副本、崩溃或并发首次请求。

### 13.10 Oversell：谁保护库存

复习推演：剩 2 张，A/B 都先读到 2，然后各买 2，最后会超卖。

必须由库存唯一 owner 原子完成检查与预留：

```sql
-- 示意方案之一，不是对本地实现的逐字抄录
UPDATE ticket_tiers
SET available_quantity = available_quantity - :q
WHERE id = :id AND available_quantity >= :q;
-- 检查受影响行数；0 表示未能预留。
```

另一种是同一本地事务中先行锁，再验证并扣减。多票档购买要保证整组检查与修改的事务性，并统一锁顺序来降低死锁。

对 owner 以外的服务暴露业务 reserve，而不是开放直接 SQL。全局 Saga 不替代这个局部原子性。

### 13.11 Dual write 为什么不可靠

| 顺序 | 崩溃窗口 | 后果 |
| --- | --- | --- |
| commit order → publish | commit 后、publish 前崩溃 | 有订单，无事件 |
| publish → commit order | publish 后、commit 失败 | 有事件，无订单 |

简单换顺序不能让两个独立系统原子提交。catch 后重试若只有内存状态，进程崩溃仍会丢失后续工作。

### 13.12 Transactional Outbox

```mermaid
flowchart LR
    TX[一个本地事务] --> O[(Business rows)]
    TX --> E[(Outbox rows)]
    E --> RELAY[Polling relay / CDC]
    RELAY --> C[Consumer]
    C --> D[(去重记录 + 业务效果)]
```

状态与待发送事件同事务提交，避免数据库更新与“记录发送意图”之间的双写缺口。

```java
@Transactional
void complete(Order order) {
    orderRepository.save(order);
    outboxRepository.save(eventFor(order));
}
```

relay 可能是 polling，也可能通过 CDC 读取事务日志，如课件提及的 Debezium / binlog 思路。CDC 是捕获传播变化的机制，不自动定义业务补偿或消费幂等。

**Outbox 不保证只投递一次。** relay 发成功后、标记已发送前崩溃，会再次发送；若先标记再发，又有丢失窗口。因此通常是 at-least-once，并由 consumer 以 eventId 去重，把去重与本地效果原子保存。

精确说法：业务提交与 outbox 记录原子；在 relay 持续重试、系统恢复及合理交付假设下实现可靠传播。不是“本地事务 commit 那一刻，远端已经收到事件”。

### 13.13 Strong / eventual consistency 与 CAP / PACELC

- 单库事务可以一起提交订单、支付与库存，提供原子可见性；具体读到哪个版本仍取决于隔离级别、事务快照和读副本等。
- 多服务本地事务允许中间状态，需要定义最终会到达的合法终态，以及恢复条件。
- Eventual consistency 不是“偶尔不一致也没关系”，而是有明确收敛机制与可说明的前提。
- CAP 讨论网络分区时 consistency 与 availability 的取舍；不是脱离分区条件随意“三选二”。
- PACELC：发生分区时 A/C；没有分区时还存在 latency/consistency 取舍。

### 13.14 课件允许的机制与必须给出的证据

| 选择 | 至少说明 |
| --- | --- |
| Saga | 各本地步骤、补偿、pivot、重试和恢复 |
| Outbox / CDC | 谁写记录、如何投递、是否重复、消费幂等 |
| Dual write + repair | 何种丢失可发生、如何发现与修复 |
| Accepted risk | 何种不一致、谁受影响、如何可见与修复 |

“A5 允许某选项”不表示无条件安全。选择之后仍要说明 no oversell、失败释放、不会重复购买、已提交购买如何完成等保证。

<a id="a5"></a>
## 14. A5 实际代码：持久化决策、恢复与切换

来源：[T-README]、[T-DESIGN]、[T-WORKFLOW]、[T-STORE]、[T-RECOVERY]、[T-BOUNDARY]、[T-METADATA]、[T-SET11]、[T-SET12]。以下是静态代码与记录的对照，未声称本次运行验证。

### 14.0 英文原文与作答表达 / Original English and exam wording

左列帮助识别概念；中列为 **Original wording**；右列为 **Exam-ready wording（paraphrase）**。

| Concept / 题干关键词 | Original wording — 核对过的原文 | Exam-ready wording — 整理表达 |
| --- | --- | --- |
| Atomic paid decision | “A successful local checkout SHALL atomically persist every order/item/payment, metadata snapshot and replay response before sending confirmation.” — [T-WORKFLOW-SPEC], repo text | The owner transaction persists the paid purchase and replayable result before attempting remote confirmation. |
| Persist compensation intent | “The service SHALL persist abort/refund intent before compensation or release and reconcile unknown outcomes through stable idempotent operation identities.” — [T-WORKFLOW-SPEC], repo text | Durable intent survives crashes and lets recovery retry the same effect rather than inventing a new operation. |
| Fenced multi-instance work | “Recovery SHALL use durable leases/epochs and per-operation scheduling so stale workers cannot reverse decisions and poisoned work does not starve healthy operations.” — [T-WORKFLOW-SPEC], repo text | Database-backed leases and epochs fence stale replicas, while per-operation backoff allows unrelated work to progress. |
| Availability of owned reads | “Order history/details SHALL enforce owner isolation, preserve response fields/live metadata behavior and use durable projections when the source is unavailable.” — [T-WORKFLOW-SPEC], repo text | The owner can serve existing order data from durable projections during a source outage, accepting stale metadata in that mode. |
| Current ownership | “orders, order items and payments are owned together by Order+Payment.” — [T-README], repo text | Order and Payment share one owner and one local atomic write; inventory and carts remain with the monolith. |

**English answer model（整理，非逐字原文）**

> Once COMMIT is durably known, confirmation failure must not release the seats or create a second purchase. The service replays the stored success and recovery retries confirmation. Before commit, it can persist ABORT and retry cancellation. If the decision itself is unavailable, the outcome remains unknown until it can be read safely.

### 14.1 版本说明与实际拓扑

TicketNoobie 本次 HEAD 为 `f427f9e`（User Service 提取），**A5 Order+Payment 大量代码与文档存在于尚未提交的工作区**。所以只看 Git HEAD 会误判为“尚未提取”；本文读取的是当前文件。

```text
Browser :3000
  → Public gateway / monolith :8080
      ├─ /auth/**, /api/users/** → User Service :8081 → User DB
      ├─ /api/orders/**, /api/payments/** → Order+Payment :8082 → Owner DB
      └─ events / tiers / inventory / cart → Monolith DB

Order+Payment → Monolith 内部 reservation / decision / release / metadata API
```

当前 order-payment-service 使用 Compose 内部地址；新服务自己的运行时身份不应直接查询 monolith DB。一次性 migration job 是需要读取两边数据库的独立角色，不能由此推断日常业务允许共享访问。

前端由 nginx 提供 SPA，API 使用 8080；当前 nginx 配置不是 API reverse proxy。架构图应区分“静态站点服务入口”与“业务 API gateway”。

### 14.2 实际所有权

| Owner | 权威业务数据 | 支撑状态 |
| --- | --- | --- |
| User Service | users / roles / user_roles | 自己的 Flyway history |
| Monolith | events、categories、tiers、库存、cart | reservations、cart guards、reference pins、metadata versions/outbox、release 去重 |
| Order+Payment | orders / order_items / payments | checkout/refund operations、持久决策、响应回放、leases/epochs、metadata projections |

projection 是只读派生数据，事件与库存的写入权仍属于单体。保留 scalar eventId/tierId 不等于重新共享 entity / repository。

### 14.3 Checkout 状态与不可变决策

代码中的主要路径：

```text
RESERVE_PENDING → RESERVED → COMMIT_DECIDED → COMPLETED
        └──────────────→ ABORT_DECIDED → ABORTED

decision: UNDECIDED → COMMIT 或 ABORT；终态决策不可反转。
```

设计文档更早的文字列过 STARTED；当前 `WorkflowStore.start()` 直接插入 RESERVE_PENDING。记流程语义，不混淆文档目标名与代码实际初始值。

### 14.4 按代码阅读一次成功 checkout

1. `WorkflowService.checkout()` 检查 workflow 开关与 key 格式。
2. 按 user/key 查询已有操作；终态请求先按指纹回放，避免对已成功购买重新验证有效期等。
3. 对新请求做 mock payment validation，持久化操作身份与脱敏支付数据。
4. 调用单体 `PUT /internal/checkouts/{operationId}/reservation`。
5. 单体在本地事务内锁用户 cart guard、相关活动 / 票档和 cart，验证整组关系与库存，扣库存、移除购买快照行、保存不可变 reservation。
6. owner 保存 reservation snapshot，`WorkflowStore.commit()` 在本地事务内写所有订单 / 行 / 支付、成功响应和 COMMIT 决策。
7. 向单体发送 decision COMMIT，使 reservation 变为 CONFIRMED；成功后 owner 标记 COMPLETED。
8. 若第 7 步暂时失败，持久工作稍后重试，已知成功响应仍可返回。

这里的订单按 event 分组创建；不能假设一次 cart checkout 永远只生成一张订单。

### 14.5 为什么 COMMIT 后确认失败不能直接失败 / 释放

当前实现的关键点是：**owner 本地 COMMIT 已经原子保存了购买事实及成功响应**。库存确认只是后续要完成的工作。

```text
Monolith              Order+Payment
RESERVED              orders/payments + COMMIT 决策提交
     X <--- confirm   网络失败
保留 reservation       回放成功；持久恢复继续 confirm
```

如果此时错误地 release seats，再让另一用户购买，原 PAID 订单就失去库存保证。当前选择向前完成，体现 pivot 后的 retryable 行为。

如果连 owner DB 的 commit 结果都无法确认，则是 unknown outcome：不能凭空断言成功或失败；代码提供可用性错误，并要求 keyed retry 最终读取持久决策。这与“已知 COMMIT，只有 confirm 失败”是不同场景。

### 14.6 ABORT、取消与 tombstone

COMMIT 之前发生错误，先在 owner 持久化 ABORT，再调用单体取消。单体恢复库存、把被移除的 cart snapshot 数量合并回当前 cart，释放临时引用与 claim。

为什么要合并而不是覆盖：用户可能在购买进行中加入了新物品；恢复旧快照不应抹掉这些新修改。

若 reserve 响应丢失，查不到 reservation 也不能证明请求永远不会到。单体接受“缺失 reservation 的 ABORT”并写 CANCELLED tombstone，阻止延迟 reserve 把已中止操作复活。

### 14.7 没有单方面按年龄释放预留

课件教学 Saga 提到预留过期，但当前 A5 **不允许单体只因过了 N 分钟就把库存加回**。

原因：owner 可能已经 COMMIT，只是确认通信失败。年龄不能证明没有付款。

当前恢复依赖持久决策；coordinator 无法访问时保留未知预留，等恢复后确认或取消。这个选择优先保护 safety，代价是数据库 / 网络持续故障时 liveness 和可售库存受到影响。

### 14.8 多副本恢复：lease + epoch / fencing

`WorkflowRecovery` 定时扫描 due checkout/refund；`WorkflowStore` 用 DB 行锁、lease owner、期限与递增 epoch 仲裁。

```text
Worker A 持有 epoch=1
→ A 卡住，lease 到期
→ Worker B claim，epoch=2
→ A 恢复后想写 decision
→ 本地事务检查 epoch / owner / lease，拒绝旧 worker
```

这解决的是跨进程 stale worker，而非仅线程内互斥。每个操作有自己的 next_attempt_at / backoff，避免一批坏操作永远挡住后续工作。

HTTP 不包在一个长期持锁本地事务里；每一步的本地提交短而明确。

### 14.9 当前幂等响应语义

| 情况 | 当前行为要点 |
| --- | --- |
| 新 key | 验证后创建 durable operation |
| 相同 user/key，仍 UNDECIDED | 409 CHECKOUT_IN_PROGRESS |
| 已有终态，指纹不同 | 422 IDEMPOTENCY_KEY_MISMATCH |
| 已 COMMIT，指纹相同 | 原成功结果，不再购买 |
| 已 ABORT，指纹相同 | 回放已记录的失败结果 |
| key 无效 | 400，预留前拒绝 |
| 无 key，成功后 cart 为空再提交 | 按原契约返回 EMPTY_CART，不承诺成功回放 |

键限制为 ASCII `[A-Za-z0-9._:-]{1,255}`，以 user 为作用域，数据库比较区分大小写。

支付比较使用批准的 reduced fingerprint 与 HMAC；不会保存完整 PAN / CVV 来追求“绝不冲突”。代价是部分不同卡号可能产生同样比较值，文档明确保留此限制。幂等请求相等的定义本身也是契约的一部分。

### 14.10 Refund 的 durable intent 与一次释放

```text
锁订单并检查 owner / PAID / COMPLETED payment
→ 必要时先确认对应 checkout
→ 本地保存唯一 refund intent 与固定 releaseId
→ 调用单体 release
→ 单体原子保存释放效果与 release 去重记录
→ owner 本地将订单 CANCELLED、支付 REFUNDED、refund COMPLETED
```

丢失 release 响应时，恢复任务重复同一 releaseId；单体比较 payload digest 并回放结果，库存只增加一次。

当前固定命名空间形如 `ops-refund:<orderId>`，避免与其他释放操作冲突。refund 的 header 并没有 checkout 那种成功 replay 语义：重复已退款请求通常安全拒绝为 409。这是文档保留的限制，**效果去重**与**HTTP 成功响应回放**不能混为一谈。

### 14.11 当前 Outbox 是 metadata propagation

`MetadataBoundary.publish()` 在相关本地变更事务中增加 per-event version 并写 `boundary_metadata_outbox`；owner 的恢复组件拉取 pending metadata，先保存 projection，再逐条 ack。

这与课件的 `PaymentCompleted` outbox 是同一种可靠意图记录思想，但**当前代码实际传播的是活动元数据，不应称为已经实现课件的 PaymentCompleted broker 流程**。

版本控制使旧事件不能覆盖新 projection。逐条 ack 避免“直接跳到最大 ID”遗漏晚提交记录。保存 projection 后 ack 丢失会重投，consumer 仍需幂等。

普通读取会尝试刷新 live metadata，source 不可用时用持久 projection；因此订单服务可在 source 故障时读取已有订单，但元数据可能陈旧。这是明确的 outage-mode trade-off，不是强一致读。

### 14.12 删除保护与历史引用

跨服务 FK 去掉后，单体通过 durable reference pins 保护已预留或历史购买引用的 event / tier；删除路径在同一 owner 上用一致锁与检查拒绝不安全删除。

只做“HTTP 查订单服务没发现引用，然后删除”存在 check-then-delete 竞争；新订单可能在两步之间生成。把可删除规则放在数据 owner 的持久边界内更易保证原子性。

退款不意味着历史引用消失；历史订单仍可能需要详情和审计。

### 14.13 数据切换与 retirement

代码 / 记录中的整体顺序：

```text
准备新 owner schema 与业务
→ source LOCAL → FROZEN，阻止相关新写
→ 复制并核对历史数据、ID、金额、关系、metadata 与引用保护
→ target 保存 migration receipt / checksum，达到 READY
→ source 进入 REMOTE，新 owner activated
→ gateway 转发到新 owner
→ 旧运行时持久化代码退役，保留受控历史归档
```

重复启动发现既有 receipt 时不能把已由新 owner 更新的数据重新覆盖。源旧表的归档、脱敏与只读保护也不同于“还在由两个服务共同使用”。

`TransitionGate` 明确拒绝将已经 REMOTE 的 owner 当作普通临时冻结后随意 thaw 回 LOCAL；切换之后回滚需要数据一致性方案，不能只改路由开关。

### 14.14 验证记录与本次工作的界限

[T-SET11] / [T-SET12] 记录：原公共回归从 starter **22 pass / 7 fail** 演进到 **29/29**；另有 **24 owner Java tests**、**15 monolith Java tests**、并发 / 丢响应 / 进程故障 / 浏览器等检查。

这些是 **2026-11-20 项目记录**，本次未重跑，也不能证明此刻 Docker、数据库与 LLM 都在线。复习要理解证据覆盖了什么：并发最后票、known commit 后 confirm 故障、退款 release 丢响应、多副本接管、投影离线读取等。

当前文档保留的限制包括开发凭据、refund replay、reduced fingerprint 碰撞，以及 source/User MySQL 的匿名 volume。多副本“可接管”不等于任何 in-flight 请求都无缝成功。

<a id="api"></a>
## 15. API 重构、Mockito 历史迁移与 OpenRewrite

来源：[S12]；[S13] 第 8 页；[S15] 第 18 页。本地未提供该 API 迁移练习的完整仓库；此处按课件讲解历史版本，不把版本号作为当前依赖建议。

### 15.0 英文原文与作答表达 / Original English and exam wording

左列帮助识别概念；中列为 **Original wording**；右列为 **Exam-ready wording（paraphrase）**。

| Concept / 题干关键词 | Original wording — 核对过的原文 | Exam-ready wording — 整理表达 |
| --- | --- | --- |
| Migration work | “Updating the dependency is one line. Adapting the client code to the new contract is the real work.” — [S12], PDF p. 14 | An API migration must preserve client intent while adapting names, signatures, removed types, and behavioral differences. |
| Compiler vs behavioral tests | “The compiler finds broken names and signatures. Behavior changes require contract reasoning and tests.” — [S12], PDF p. 15 | Compilation catches many structural incompatibilities, but successful compilation does not establish behavioral compatibility. |
| Typed matching | “Method pattern = declaring type + method name + parameter types” — [S12], PDF p. 18 | Use a type-aware method pattern so unrelated methods with the same name are not changed. |
| Recipe composition | “A recipe is a named, reusable transformation.” — [S12], PDF p. 19 | A composed recipe matches typed call sites and applies ordered transformations consistently. |
| Unresolved types | “Missing type attribution can prevent a match.” — [S12], PDF p. 18 | A recipe that changes nothing may have incomplete type information; inspect attribution and diagnostics before concluding there are no affected calls. |
| Honest verification | “Never delete or weaken a test to hide a regression.” — [S12], PDF p. 16 | Record baseline failures, preserve the original tests, review the diff, and replay the migration on a clean checkout. |

**English answer model（整理，非逐字原文）**

> For the historical Mockito migration, I would match InvocationOnMock.getArgumentAt(int, Class), remove the Class argument, rename the method to getArgument, and inspect type inference at every affected call site. I would compile and run unchanged tests, because preserving the client's intent requires more than making the compiler accept the new API.

### 15.1 API migration 的工作量在哪里

依赖版本号只需改一行，但客户端需要适配新的类型、名称、参数和行为契约。

| 变化 | 编译器一般能否发现 | 还需做什么 |
| --- | --- | --- |
| Rename / move | 通常能 | 更新引用与 imports |
| Signature / generic type | 多数能 | 核对推断、参数语义与返回类型 |
| Removed API | 能 | 找语义合适的替代，未必一对一 |
| Behavioral contract | 可能编译通过 | 读契约、运行测试，核对默认值 / 顺序 / 副作用 |
| Deprecated only | 通常只是 warning | 规划迁移，不等同当前已破坏 |

### 15.2 可靠迁移流程

```text
旧版本建立 build/test baseline
→ 阅读 old/new contract
→ 按类型定位全部受影响调用
→ 最小适配或可重复 recipe
→ 审查 diff、测试、clean replay
```

必须记录既有失败，否则升级后无法区分旧问题与回归。不能通过删测试、skip 或修改预期来制造成功。

### 15.3 手工、确定性自动化与 AI

| 方式 | 谁决定 | 如何应用 | 强项 | 风险 |
| --- | --- | --- | --- | --- |
| Manual | 开发者 | 手改 / IDE refactoring | 上下文控制强 | 多调用点易漏改 |
| Deterministic | 开发者定义规则 | AST / typed recipe | 可审计、可重复、适合规模化 | 匹配或规则错误会被批量复制 |
| AI-assisted | 开发者给目标与约束、审查输出 | 草拟手工修改或 recipe | 探索与起草快 | 看似合理但契约不正确 |

这不是“人类思考或自动化”二选一。AI 可帮助写 deterministic recipe；工程师仍负责其规则与证据。

### 15.4 Mockito 1.10.19 → 2.1.0 的例子

课件核心例子：

```java
// old
String name = invocation.getArgumentAt(0, String.class);
// new
String name = invocation.getArgument(0);
```

旧签名：`<T> T getArgumentAt(int, Class<T>)`；新签名：`<T> T getArgument(int)`。

需要删除类型参数位置的实参，并改名；删除 Class 参数后，泛型推断依赖赋值 / 调用上下文，不能假设每个调用点都可以盲目删掉第二参数。

课件也列出 ArgumentCaptor.forClass、Mockito.mock 签名变化、PrintableInvocation 被替换 / 移除，以及某些嵌套注解路径变化。它们需要分别读对应版本契约，不能从一个简单例子推导全部 API。

### 15.5 为什么 typed matching 优于全局字符串替换

```java
inv.getArgumentAt(0, String.class);   // Mockito InvocationOnMock
sheet.getArgumentAt(0, String.class); // 无关业务类
```

method pattern 应包含 declaring type + method name + parameter types，例如：

```text
org.mockito.invocation.InvocationOnMock getArgumentAt(int, java.lang.Class)
```

类型缺失可能使 recipe 不匹配。没有修改既可能是“无需修改”，也可能是 classpath / attribution 不完整，必须看 diagnostics。

### 15.6 OpenRewrite：match → transform → compose

- LST（Lossless Semantic Tree）在结构与类型信息之外保留格式相关信息，帮助产生可审查 diff。
- Recipe 是命名、可复用的变换。
- YAML 可以配置并组合既有 recipes；不是每个变换都要自行写 visitor。
- 无法用现成 recipe 表达的逻辑才需要额外编程。

课件的概念组合：

```text
getArgumentAt(int,Class)
    → DeleteMethodArgument(index=1)
getArgumentAt(int)
    → ChangeMethodName(newName=getArgument)
getArgument(int)
```

中间 `getArgumentAt(int)` 不属于任一目标版本的合法调用，是组合内部中间态。必须验证组合执行时签名 attribution 与匹配顺序仍符合该 recipe 版本。

[S12] 明确把这个组合标为 conceptual / 未执行示例。本文不提供未经本地执行的 YAML 并声称可直接复现；重点是理解匹配、步骤依赖和最终验证。

### 15.7 迁移的不只是 Java 调用

[S13] 展示 ari-toolkit 中 Mockito 与 PowerMock artifact / version 一起调整，以及保留旧 Gradle wrapper 以兼容 legacy build DSL 的情形。

因此一次迁移可能同时涉及源代码、测试代码、构建依赖与插件。不能把“升级所有工具到最新”当作必要步骤；先保持可复现 baseline，再做与目标有关的最小改动。

<a id="spec"></a>
## 16. Spec-driven Refactoring 与构建工具

来源：[S13]；[S14] 第 27—28 页；TicketNoobie [T-SPECS]。

### 16.0 英文原文与作答表达 / Original English and exam wording

左列帮助识别概念；中列为 **Original wording**；右列为 **Exam-ready wording（paraphrase）**。

| Concept / 题干关键词 | Original wording — 核对过的原文 | Exam-ready wording — 整理表达 |
| --- | --- | --- |
| Spec-driven intent | “Write the change down before the code. Copilot and you work from the same plan.” — [S13], PDF p. 11 | A specification externalizes the developer's intent, constraints, scenarios, and definition of done before implementation. |
| Characterization | “A characterization test pins current behavior, not ideal behavior.” — [S13], PDF p. 14 | Characterize existing behavior before structural changes, even when the behavior appears unusual. |
| Frozen constraint | “No edits at all: not the body, not even the class declaration.” — [S13], PDF p. 17 | The adapter must satisfy the target interface without modifying the frozen adaptee, including its implements clause. |
| Dependency inversion through an adapter | “Main names only the interface: not LegacyRepository, and not the adapter class.” — [S13], PDF p. 25 | The business entry point accepts an abstraction, while the composition root chooses a concrete adapter. |
| Adapter intent | “The adapter takes the shape the client wants and delegates to the adaptee.” — [S13], PDF p. 25 | An object adapter translates the expected interface through composition and delegation. |

**English answer model（整理，非逐字原文）**

> OpenSpec records what must hold, while a rewrite recipe encodes how to transform matching source. Neither replaces verification. For a frozen LegacyRepository, I would introduce a target interface and an object adapter, inject the abstraction into Main, and verify both the behavior and an empty diff on the frozen file.

### 16.1 Prompt 中省略的知识会变成猜测

“把 Main 改成使用 repository interface”没有说明：

- 哪些输出必须保持？
- LegacyRepository 是否冻结？
- 可否修改生产代码来方便测试？
- 随机行为应如何断言？
- 什么才算完成？

Spec 把这些约束变为可审查、可追踪的产物，并不自动验证它们。

### 16.2 四类 OpenSpec 文件

| 文件 | 回答的问题 |
| --- | --- |
| proposal.md | 为什么改、范围是什么 |
| design.md | 技术方案、决策与权衡 |
| tasks.md | 可执行实现 / 验证清单 |
| specs/<capability>/spec.md | SHALL requirements 与 WHEN/THEN scenarios |

课堂循环：Propose → Review → Apply → Verify → Archive。归档后 capability specs 应同步到 `openspec/specs`；只移动变更目录、没有 spec delta，会导致主规格漏记实际约束。

工具命令随版本变化，课件比较了 `/opsx-*` 与 `/openspec-*`。考试应理解流程；实际操作按仓库固定版本，不把课件命令名当成永恒接口。

### 16.3 Scenario → Test

```text
Requirement: Full-time paycheck calculation
SHALL: salary/26 + bonus × studentCount

WHEN salary=120000, bonus=100, studentCount=2
THEN payable=120000/26.0+200
```

测试对应 Arrange / Act / Assert，相同业务数值应能追踪回 scenario。只通过 spec 格式校验，不表示公式已被正确实现。

### 16.4 Characterization：固定当前行为

课件 PartTimePaycheck 当前随机抽取 0—80 小时，并存在“hours>40 才按 rate×hours 算，否则 0”的旧行为。

characterization 阶段的合适断言：

```text
base ∈ {0} ∪ {rate × h | h ∈ 41..80}
```

不应为了让测试简单就先注入 Random、暴露 hours 或修复工资算法；这些都属于另外的生产变更。也不能每次期待一个随机的固定金额，制造 flaky tests。

课件另说明 LegacyRepository 使用固定 H2 内存库地址，同一 JVM 中重复初始化会与 seed 冲突。因此共享一个实例是该练习的约束，不能从此推导所有 repository 都必须全局 singleton。

### 16.5 Frozen LegacyRepository 为什么导向 Object Adapter

约束：不能改类体，连声明加 `implements DepartmentRepository` 都不允许。

合理结构：

```text
Main.run(DepartmentRepository)
         ↑ Target interface
LegacyDepartmentRepositoryAdapter implements Target
         │ holds / delegates
         ↓
LegacyRepository（冻结）
```

```java
interface DepartmentRepository {
    List<Department> fetchDepartmentsWithStudentsAndProfessors();
}
class LegacyDepartmentRepositoryAdapter implements DepartmentRepository {
    private final LegacyRepository legacy;
    LegacyDepartmentRepositoryAdapter(LegacyRepository legacy) {
        this.legacy = legacy;
    }
    public List<Department> fetchDepartmentsWithStudentsAndProfessors() {
        return legacy.fetchDepartmentsWithStudentsAndProfessors();
    }
}
```

Main 的业务入口只依赖接口；composition root 可以选择具体 adapter。测试可注入 fake repository。验证还需确认冻结文件 diff 为空，而不只是全部测试通过。

### 16.6 OpenSpec 与 OpenRewrite 的分工

| OpenSpec | OpenRewrite |
| --- | --- |
| 记录意图、约束、行为与完成条件 | 实现结构匹配与可重复源码变换 |
| 可以描述失败场景与冻结文件 | 可以按类型大规模改调用与依赖 |
| spec 正确不代表实现正确 | recipe 执行完不代表契约保持 |

可以先用 spec 规定迁移要求，再用 recipe 实施，最后用测试与 diff 验证。

### 16.7 Strong spec 应写失败与不变量

弱规格：“系统应完成付款并生成订单。”

较强规格：

```text
WHEN reserve 已提交，但付款校验失败
THEN 不生成已付款订单，持久记录 ABORT，并可恢复地释放库存。

WHEN 已知付款订单 COMMIT，confirm 响应丢失
THEN 同 key 重试回放同一成功，恢复继续 confirm，不释放已售库存。

WHEN 同 user/key 同时由两个副本处理
THEN 至多产生一个购买结果，旧 epoch 不能覆盖新决策。
```

时间界限、故障假设和 API 状态也要写清楚；例如依赖永久不可用时，不能无条件承诺 N 秒内完成所有补偿。

### 16.8 Build tools 为什么属于安全网

可复现构建把 resolve → compile → test → package 变成统一流程。wrapper 固定构建工具版本，build file 固定依赖和插件；但动态版本、环境差异或未固定的外部输入仍可能影响重现性。

| 方面 | Maven | Gradle |
| --- | --- | --- |
| 描述 | pom.xml、约定优于配置 | Groovy / Kotlin DSL，build as code |
| 执行模型 | 固定 lifecycle phases | task dependency graph |
| 例子 | package 会执行之前相关阶段 | 任务由 dependsOn 组织 |
| 优点 | 统一、可预测 | 灵活、增量构建与缓存 |
| 代价 | 非标准流程往往要插件 | 自定义逻辑易复杂，版本升级需核对 |

`UP-TO-DATE` / `FROM-CACHE` 是增量机制的状态，不代表错误；但验证改写后的源码时需要避免陈旧 class 隐藏问题，因此项目规格特别要求 clean rebuild 并确认测试实际执行。

<a id="verification"></a>
## 17. 如何验证“行为保持”与“结构改善”

来源：[S01] 第 16、21、30—32 页；[S12] 第 16 页；[G-SPEC]；两个项目的测试与验证文档。

### 17.0 英文原文与作答表达 / Original English and exam wording

左列帮助识别概念；中列为 **Original wording**；右列为 **Exam-ready wording（paraphrase）**。

| Concept / 题干关键词 | Original wording — 核对过的原文 | Exam-ready wording — 整理表达 |
| --- | --- | --- |
| More than compilation | “Correctness is more than generating compilable code.” — [S01], PDF p. 31 | A transformation needs evidence for reference correctness, preserved behavior, and the intended structural improvement. |
| Structural correctness | “Targets the intended elements and updates references consistently.” — [S01], PDF p. 31 | Inspect the source diff to ensure that the responsibility actually moved and that all affected references were repaired. |
| Tests unchanged | “Keep the provided test classes unchanged. Do not delete, disable, skip, or weaken tests or change expected results.” — [G-SPEC], project specification | Before-and-after results must use the same unweakened behavioral oracle. |
| Tests must execute | “Verify that tests actually execute.” — [G-SPEC], project specification | Record executed, failed, errored, and skipped counts; a successful build with no discovered tests is insufficient. |
| Clean rebuild | “Apply the automated refactoring, then clean, rebuild, and rerun the same tests on the transformed source.” — [G-SPEC], project specification | Compile the generated source from clean outputs so stale classes cannot hide transformation errors. |

**English answer model（整理，非逐字原文）**

> I would establish the baseline, transform source derived from the input, inspect the diff, clean and rebuild the transformed system, and run the unchanged tests. I would also remeasure all affected methods, including newly extracted ones, and report remaining smells, unsupported cases, and the reason for stopping.

### 17.1 三种证据，不能互相代替

| 证据 | 能支持的结论 | 无法单独支持的结论 |
| --- | --- | --- |
| 编译 / binding 检查 | 类型、名称、语法、部分访问约束有效 | 结果、异常、副作用完全相同 |
| 行为测试 / 数据检查 | 指定案例与不变量成立 | 所有输入等价、责任已正确转移 |
| source diff / 重新度量 | 结构确实改变、目标信号变化 | 新行为与旧行为完全一致 |

自动重构的完整报告应同时覆盖：transformation correctness、behavior evidence、structural improvement、assumptions / limitations。

### 17.2 Characterization、regression 与 specification tests

- Characterization tests：记录现有行为，适合不清晰的 legacy code；不自动代表理想需求。
- Regression tests：防止后续改动破坏已固定行为。
- Specification tests：验证明确要求的业务行为；可以表达要修复的问题。

三者可能重叠，但作用不同。如果旧测试固定了一个 bug，要修复时应作为明确行为变更来讨论，不能暗改预期后继续把整个任务称为纯重构。

### 17.3 Movie Rental 的验证清单

| 维度 | 例子 |
| --- | --- |
| 定价边界 | Regular 2/3 天，Children 3/4 天，NewRelease 1/2 天 |
| 组合 | 空 rentals、多个 rentals、不同电影类型混合 |
| 积分 | new release bonus 边界，其他类型基础积分 |
| 文本 | 标题、tab、换行、金额显示及结尾文本保持 |
| 异常 / 特殊输入 | 测试已覆盖的 0、负天数或其他特殊输入不能随意“合理化” |
| State | 同一 Movie 切换分类前后分别采用正确策略 |
| 结构 | amount 位于 Movie，Customer 使用新路径，旧计算不再复制 |

最后一行必须看 diff 或 AST；空实现、未被调用的新方法、只改名都可能在弱测试下逃过检查。

### 17.4 Extract / Move 工具测试应覆盖什么

1. 候选层：相同变量、不同 binding 同名变量、相邻与非相邻语句、overlap / duplicate。
2. 安全层：跨 block、控制转移、checked exception、未解析类型、输入输出。
3. 排序层：benefit、size difference、overlap 与 tie-break 的边界。
4. 改写层：生成后用新源码 clean compile，不能依赖旧 class。
5. 行为层：在代表输入上比较变换前后返回值、文本与副作用。
6. 集成层：从真实输入路径生成变换，不硬编码 fixture 文件名或行号。
7. 终止层：无候选、无收益、新方法仍复杂、重复状态、迭代上限。
8. 命名层：真实本地推理、非法响应、keyword、冲突、服务离线 fallback。

当前团队 workflow 测试会把生成文本写入临时 source 目录，调用 Java compiler，再反射比较行为；这比仅断言输出字符串含某个方法名更有说服力。但固定 NAMER 测试不证明 LLM 联通，有限输入比较也不是一般等价证明。

### 17.5 服务提取的验证矩阵

| 范围 | 应覆盖的风险 |
| --- | --- |
| Contract | paths、status、body、headers、null、权限 |
| Data | IDs、数量、金额、角色、历史引用、脱敏 |
| Isolation | 新服务只用自己的 DB；另一个库停用后本地读是否可用 |
| Concurrency | 最后票、同 key 并发、不同 key 同 cart、并发 refund |
| Faults | commit 前后崩溃、请求丢失、响应丢失、恢复任务重启 |
| Multi-instance | stale worker、lease 到期、重复消费、实例退出 |
| Migration | fresh install、旧库升级、重复 job、不覆盖新 owner 数据 |
| UI | 登录、购买、历史、详情、退款、刷新后重试 |

HTTP happy path 成功不足以验证分布式协议，因为大多数关键错误位于两个 commit / 请求之间。

### 17.6 记录测试结果的正确方式

应记录命令、输入版本、JDK / 构建配置、实际 executed / failed / errored / skipped 数、输出路径与是否 clean。

```text
不充分：BUILD SUCCESSFUL
更充分：指定源码版本 clean build，实际执行 N tests，0 failures/errors，
       与变换前使用相同、未修改的测试，并附 source diff 与 before/after 指标。
```

零测试、全部 skipped、只运行编译、旧缓存产物都不能代替规格要求的测试执行。

### 17.7 改善度量也要固定实验条件

比较前后应固定：源目录、包含测试与否、外部依赖、Java 版本、度量公式、阈值与过滤规则。

建议同时报告绝对值、变化与目标：例如 `maxCC: 18→9；threshold=10；全部新旧方法重测`，而不是仅写“减少 50%”。总 LOC 增长不一定坏，wrapper 增多也不一定好，要回到责任和变化成本。

<a id="quick-review"></a>
## 18. 易错点与考前速查

### 18.1 高频判断题

| 常见说法 | 判断与修正 |
| --- | --- |
| 测试全绿就证明重构完全正确 | 测试只提供覆盖范围内的证据，还要看结构、数据和风险 |
| Metric 高，所以必须某一种重构 | 高值给出检查线索，诊断决定操作 |
| Smell 就是 bug | smell 是可疑结构，可能无行为错误 |
| 两个 if 的 CC 是 4 | 独立真假组合可为 4，CC 通常为 3 |
| 任何工具的 CC / LCOM 都相同 | 必须说明构造计数、单位、变体与边界约定 |
| Complex Class 就是总 CC 或 LOC 大 | 核心检测规则是某个方法 CC>10 |
| 提取后原方法低于阈值就解决了 | 新方法仍可能超过阈值，要检查整个目标范围 |
| Extract 必然减少 WMC | 新方法有基础路径，WMC 可能增加 |
| 类小就是 Lazy Class | 框架类型、DTO、接口可能合理地小 |
| Feature Envy 就是外部调用总数多于内部 | 当前规则对每个外部类分别比较，不是仅看总和 |
| Feature Envy 能读懂字段归属与业务规则 | 当前核心实现主要数解析到的方法调用 |
| `.append()` 长链必然设计有问题 | 工具可能触发，但 fluent 与结构导航需区分 |
| Shotgun 的 CC>6 是圈复杂度 | 这里指 ChangingClasses |
| 多接口就满足 DIP | 还要看依赖方向和高层是否依赖细节 |
| State 与 Strategy 靠图就能区分 | 结构相似，需按意图和转换归属判断 |
| Visitor 描述 AST 的树结构 | 树结构是 Composite 的问题，Visitor 组织操作 |
| Singleton 适合所有共享对象 | 需要唯一性不变量；共享可用 DI 管理 |
| 布尔角色列天然违反 1NF | Boolean 是单值，主要是扩展性与角色建模问题 |
| 自增主键天然违反 2NF | 应检查 FD 与候选键；另需业务唯一约束 |
| 所有 FK 合法就保证数据关系正确 | event/tier 可能各自存在却父子不匹配 |
| Flyway 自动 rollback / 自动设计迁移 | 它记录并执行迁移，恢复与业务变换由团队设计 |
| 修改 V1 就能升级已部署系统 | 已应用版本不重跑；应新增 forward migration |
| 课件 proposed V15 就是项目 V15 | 版本必须绑定具体数据库和历史 |
| 前端仍能登录就证明提取成功 | 还要验证新账号、权限、旧依赖消失和数据所有权 |
| JWT 是加密的，所以能放秘密 | 常见签名 JWT 的 payload 可读 |
| gateway 验过 token，下游可无条件信任 | owner 仍应验证身份并执行授权 |
| `@Transactional` 能回滚远端 HTTP 写 | 只覆盖本地事务资源，除非有额外分布式机制 |
| 超时代表对方没执行 | 是 unknown outcome，可能已提交但响应丢失 |
| Saga compensation 等同数据库 rollback | 补偿是新业务事务，中间状态可能已经可见 |
| Saga 自动拥有全局隔离 | 需要 semantic locks / 预留等控制，仍不同于完整隔离 |
| Outbox 保证消息只收到一次 | 通常 at-least-once，需要幂等消费 |
| 开始两个服务就实现独立演进 | 共享 schema、循环调用或强制同步发布仍可能耦合 |
| A5 当前有 PaymentCompleted broker | 当前主要是 durable decision + HTTP 恢复，metadata outbox；不要套用教学示意 |
| 两份 RefactoringTool 的 ComplexClass 阈值相同 | Course 为 10，当前团队版本为 8，必须标明版本 |
| 当前 RefactoringTool run 一律只做检测 | Course 仍是检测；当前团队 CLI 在启用 `-r` / `--refactor` 后已进入 driver，且就地改写源码 |
| 固定名称的单元测试证明本地 LLM 成功 | 只证明命名接口可被回调使用 |

### 18.2 公式速查

```text
CC = E−N+2 = 1 + decisions                  // 指定口径
WMC = Σ CC(method)
NP = N(N−1)/2
TCC = NDC/NP                               // 本工具 N≤1 → 1
LCOM1(class) = max(0, P−Q)
LCOM2(class) = 1−s/(m×a)
LCOM3(class) = (m−s/a)/(m−1)                 // 本工具处理 m≤1 / a=0
LCOM4 = method graph 的 connected components
CINT = 外部不同被调用方法数
CDISP = provider classes / CINT             // CINT=0 → 0

SEMI LCOM2(method body) = max(0,Pstmt−Qstmt)
Benefit = L(original)−max(L(extracted),L(remaining))
SizeDifference = |sizeA−sizeB|/min(sizeA,sizeB)
Overlap = shared/max(sizeA,sizeB)
```

### 18.3 五种闭环，各用一句话讲清

- Code：方法混杂责任 → Extract → 原行为测试 + 新旧方法复杂度。
- Design：行为依赖别人的数据 / 策略 → Move / 接口调整 → 协作与契约测试。
- Database：事实冗余或约束缺失 → expand/migrate/contract → 旧库升级、数据与权限检查。
- API：客户端不符合新契约 → typed adaptation → 编译 + 行为测试 + clean replay。
- Architecture：所有权与事务耦合 → Strangler / service extraction → 故障、重试、补偿和独立数据验证。

### 18.4 需要熟练口述的英文关键词

| 术语 | 简明含义 |
| --- | --- |
| Observable behavior | 约定范围内可从外部观察到的行为 |
| Characterization test | 固定当前行为的测试 |
| Preconditions | 变换前必须成立的安全条件 |
| Cohesion / Coupling | 相关责任是否聚在一起 / 对外依赖程度 |
| Feature Envy | 行为过度依赖外部对象的数据或行为 |
| Ripple effect | 一处改变传播到其他位置 |
| Semantic lock | 通过业务状态限制冲突行为 |
| Pivot | 之后主要向前完成的决策点 |
| Compensation | 语义撤销先前效果的新事务 |
| Idempotency | 重复同一操作不产生额外效果 |
| At-least-once | 可能重复，但会持续尝试交付 |
| Fencing token / epoch | 拒绝过期执行者写入的递增身份 |
| Tombstone | 保存已删除 / 已终止事实以阻止迟到操作复活 |
| Projection | 由权威数据派生的读模型 |
| Expand / migrate / contract | 先加、迁移验证、最后去旧 |

<a id="english-command-words"></a>
### 18.5 读懂全英题干：command words 与回答重点

以下是题干识别与答题训练用的整理表达，不是原课件逐字引文。

| Command word / 常见题干 | What the answer must do / 需要交付什么 |
| --- | --- |
| **Define** refactoring / cohesion / idempotency. | State the concept and its distinguishing constraint. A definition of refactoring must include behavior preservation. |
| **Compute / Calculate**, showing your work. | State the formula, identify the counted entities, show intermediate counts, and give the result under a clear counting convention. |
| **Identify / Name** the smell. | Give the specific smell and cite the observed evidence. Do not answer only with a metric name or a refactoring operation. |
| **Diagnose** the design flaw. | Explain which responsibility, abstraction, or dependency is wrong and why it makes changes risky. |
| **Distinguish / Compare** A and B. | Use common dimensions: intent, structure, ownership, guarantees, failure behavior, and trade-offs. Include the decisive difference. |
| **Propose / Refactor** a design. | Name a concrete transformation, its target, the first safe step, affected references, and relevant preconditions. |
| **Justify / Defend** your choice. | Link evidence and requirements to the design choice, then explain its cost or limitation. |
| **Explain what happens if** a service crashes. | Draw or describe the timeline, mark durable commits, identify what each participant knows, and explain retry or compensation. |
| **Verify / Demonstrate** behavior preservation. | Give executable checks and structural evidence, not a claim that the code looks cleaner. State the scope and limits of the evidence. |
| **Critique** a detector or proposed solution. | Discuss false positives, false negatives, counting rules, context, and the gap between a candidate and a safe transformation. |

**常见词义区别 / Distinctions to keep in an English answer**

- **Preserve vs improve**: preserve the required behavior; improve the internal structure. Do not claim that a changed result is preserved merely because the new result is better.
- **Suggest vs apply**: a recommendation identifies a candidate; application actually rewrites the source and repairs dependencies.
- **Resolved vs improved**: a smell can improve without being eliminated. State the remaining value and threshold.
- **Abort vs unknown**: an unavailable response or database does not prove an ABORT decision.
- **Rollback vs compensate**: rollback concerns a local transaction; compensation is a new business transaction with observable history.
- **Retry vs replay**: retry attempts work again; replay returns a previously recorded result. Safe protocols define when each occurs.
- **Delivery vs effect**: duplicate delivery is compatible with one business effect when consumption is idempotent.
- **Deployable vs changeable**: deployment independence does not remove shared contract obligations.
- **Current fact vs historical snapshot**: a current fact follows its authoritative owner; an intentional snapshot preserves a fact captured at a particular time.

### 18.6 One-minute English review（整理，非逐字原文）

> Refactoring is a disciplined structural transformation constrained by required observable behavior. Metrics quantify structure, smells flag candidates, and design principles guide diagnosis. Choose responsibilities using data, policy, expected change, and coupling. Check preconditions, repair references, and verify both behavior and structural improvement. For persistent data, preserve information and migrate forward through compatible steps. For service extraction, establish ownership and explicitly replace the guarantees lost at the transaction boundary. Timeouts create uncertainty; durable decisions, stable operation identities, idempotency, compensation, and reliable propagation make recovery possible. Tools and AI can generate edits, but the developer remains responsible for the contract, the evidence, and the limitations.

<a id="practice"></a>
## 19. 练习题、参考解法与答题模板

以下是根据课程材料整理的练习，不是对真实考试题目的预测。建议先遮住答案独立完成。

### 19.1 概念自测

1. 一个方法执行结果正确，但同时做 SQL、业务校验和 JSON 组装：为什么仍值得重构？
2. 高 CBO 与低 TCC 各说明什么？下一步读什么证据？
3. 两个顺序 if 为什么 CC=3，而不是 4？
4. 一个 20 行 interface 被判 LazyClass，应不应该立即删除？
5. Source 每个方法只调用 Other 一次，own=0：工具报告 envy 后能否直接 Move？
6. 何时 State 比 Strategy 更准确？何时 Bridge 比 Composite 更准确？
7. 删除 role flags 前为什么要回填每一个 true，而不是只保留最高角色？
8. 有 event FK 和 tier FK，为什么还可能买错活动的票？
9. 单体只保留 token 验证后，User Service down 是否使所有业务请求必然失败？
10. 库存 reserve 请求超时后，为什么不能立即加回库存？
11. 一条 outbox 消息处理完成后，ack 丢失，系统需要什么保证？
12. 测试没有失败，但测试发现数为 0，为什么不满足组项目验证要求？

参考要点：

| 题号 | 参考答案 |
| --- | --- |
| 1 | 运行正确与修改成本是不同维度；多变化原因混合，需分层 / 责任边界及行为基线 |
| 2 | 高对外依赖、低 public-method 字段关联；读具体依赖、方法字段群、变更历史与业务职责 |
| 3 | CC 是独立控制流基路径数，基础 1 加两个决策；四种组合不等于四条独立路径 |
| 4 | 不应机械删除，接口的语义边界可能很有价值，Q1 只是相对规模信号 |
| 5 | 不可直接决定；合理委托也可能触发，需看 policy、目标可编辑性、参数 / 可见性与后果 |
| 6 | 内部状态 / 生命周期决定行为用 State；客户端选算法用 Strategy；独立维度用 Bridge，递归包含用 Composite |
| 7 | membership 数据承载所有既有角色事实，丢掉次级角色可能改变权限与 DTO |
| 8 | 两个引用都存在，但 tier.event_id 可能与订单 / cart.event_id 不同 |
| 9 | 不必然；已有 token 可本地验证，登录 / 用户查询仍受影响；不能外推所有依赖都已消除 |
| 10 | 对方可能已提交甚至 owner 已决定购买；应查持久结果 / 用同 operationId 恢复，不能把 timeout 当 abort |
| 11 | 重投安全；消费效果与去重记录同事务保存，按 eventId 幂等 |
| 12 | 没有执行任何行为检查；必须确认原测试实际被发现与运行 |

### 19.2 计算题 A：CC 与 switch

题目：对期末课件简化 `amountFor()`，有 Regular / NewRelease / Children 三个 case，Regular 与 Children 各一个 if，没有 default。按当前 visitor 算 CC。

```text
基础路径 1
三个 SwitchCase +3
两个 IfStatement +2
总计 CC=6
```

如果增加 default，当前 visitor 会再加 1，即使注释写“不计 default”。若题目指定别的标准，请说明 switch 计数约定。

该方法明显依赖 Rental / Movie 的价格码与天数，是 Feature Envy 的候选，但“工具一定触发”还需看具体 binding、排除规则和 own / external 调用计数。它不满足 CC>10 的 ComplexClass；短例子也未必满足 MLOC>30。

### 19.3 计算题 B：LCOM / TCC

设三个 public instance methods：

```text
m1 → {a}
m2 → {a,b}
m3 → {c}
字段 a,b,c；没有间接调用。
```

答案：

```text
方法对共 3：相关 1 对，不相关 2 对
LCOM1 = 2−1 = 1
TCC = 1/3

m=3，a=3，s=1+2+1=4
LCOM2 = 1−4/9 = 5/9
LCOM3 = (3−4/3)/2 = 5/6
LCOM4 = 2（m1/m2 一组，m3 一组）
```

若新增 m2 调用 m3，LCOM4 可能变为 1；TCC 是否改变需看它追踪间接字段的具体规则，不能无条件套用同一图。

### 19.4 计算题 C：核心 detector 边界

给定：class CLOC=600、TCC=0.4、project avgTCC=0.5；某方法 MLOC=31、avgMLOC=35、CC=11、chain=3、ChangingMethods=9、ChangingClasses=7。

参考：

- GodClass：触发，600>500 且 0.4<0.5。
- LongMethod：不触发，31 不大于 35。
- ComplexClass：触发，因为包含 CC=11 的方法。
- MessageChain：不触发，3 不大于 3。
- ShotgunSurgery：触发，9>8 且 7>6。
- FeatureEnvy / LazyClass：缺少相应计数 / Q1，不能推断。

### 19.5 计算题 D：SEMI 分组与排名

A 有 10 条，B 有 12 条，重叠 8 条；原方法 L=40，A 提取后两部分 L=3/15，B 为 0/28。

```text
size difference = 2/10=0.2
overlap = 8/12≈0.667
→ 当前 ranker 可分组。

benefitA=40−max(3,15)=25
benefitB=40−max(0,28)=12
normalized difference=13/25=0.52 > 0.01
→ A 是 primary，B 是 alternative。
```

补充问：如果 A 的原方法 CC=15，提取后 remaining=1、extracted=15，应不应该用于解决 Complex Class？

答案：不应仅据 benefit 采用；最坏方法复杂度未下降，要过 smell-specific evaluator。

### 19.6 综合题 E：读 OrderReport

按 [S11] 第 38 页简化代码，忽略 import / class 行：

```java
class OrderReport {
    private Customer customer;
    private Inventory inventory;

    public String shippingZip() {
        return customer.getAddress().getCity().getZip().trim();
    }
    public boolean canShip(String sku, int qty) {
        return inventory.count(sku) >= qty;
    }
    public int reserveAll(String sku, int qty) {
        if (!canShip(sku, qty)) return 0;
        inventory.lock(sku);
        inventory.reserve(sku, qty);
        inventory.log(sku);
        inventory.unlock(sku);
        return qty;
    }
    public String summary() {
        if (customer != null && inventory != null)
            return "Ship to " + shippingZip();
        return "empty";
    }
}
```

假设调用 binding 完整、Customer/Address/City/Inventory 都属于输入系统、trim 为 JDK 调用，按 Course 核心规则：

| 方法 | CC | 最长链 | Feature Envy 分析 |
| --- | --- | --- | --- |
| shippingZip | 1 | 4 | own=0；Customer / Address / City 各 1，可能各一条 envy；trim 不计入 envy |
| canShip | 1 | 1 | own=0，Inventory=1，触发候选 |
| reserveAll | 2 | 1 | own canShip=1，Inventory=4，触发 |
| summary | 3 | 1 | if + `&&` 两个决策；调用 shippingZip 属 own，无上述外部 envy |

字段集合为 `{customer}`、`{inventory}`、`{inventory}`、`{customer,inventory}`，方法对总数 6，相关 4 对：

```text
TCC=4/6=2/3
LCOM1=max(0,2−4)=0
LCOM2=1−(1+1+1+2)/(4×2)=3/8
```

设计分析：`reserveAll` 将锁、预留与解锁顺序暴露给外部协调者。更好的库存 API 可能是一个原子的业务 reserve 操作，并以事务 / finally 等机制保证失败清理。不能只把 `lock()` 这几行放到另一个方法就假设并发正确。

这里不计算 MLOC：题目排版已经简化，AST 起始行与花括号位置改变会影响本工具结果；应在固定原始 fixture 上计算。

### 19.7 设计题 F：冻结类 + DIP

题目：Main 直接调用 LegacyRepository，但禁止修改后者任何内容。如何让 Main 依赖抽象？

答案要点：定义面向客户端需要的 Target interface，新增 object adapter 包装 LegacyRepository，Main.run 接受 Target，由组装入口注入 adapter。验证输出、测试与 frozen file diff 为空。不能通过在冻结类声明上加 implements 规避约束。

### 19.8 数据库题 G：安全删除冗余活动列

题目：ticket_tiers 冗余活动标题和日期，需要删除。不能停留在一句 `ALTER TABLE DROP`。

参考步骤：

1. 确认这些列表达当前事实，而非购买快照。
2. 检查 events 与 tier copies 的不一致，确定权威来源与修复政策。
3. 加新迁移与应用 join / mapping，保持公开 JSON 字段。
4. 旧新版本兼容期间管理读写路径，确认无旧消费者。
5. 用下一次 contract migration 删旧列。
6. 对 fresh / upgrade、行数、关系、字段语义和业务回归验证；准备备份 / forward fix。

### 19.9 架构题 H：为何 Order+Payment 不再拆成两服务

先陈述不变量：订单、订单项、完成的支付记录应原子形成。放在同一 owner DB 中可用一个本地事务维护；分开会再增加一个跨服务一致性协议。

如果未来业务明确要求独立伸缩、不同合规边界或真实 provider 集成，可以重新评估，但必须把新的事务、幂等、补偿与审计成本一起说明，不能只说“微服务应该越小越好”。

### 19.10 故障题 I：付款后 confirm 超时

必须先区分：

- **已知 owner COMMIT**：当前 A5 保留成功，重试 confirm；不能 release 已售库存。
- **owner commit 结果未知**：以相同 key 查询 / 重试持久结果；不能自造失败或成功。
- **确认尚未越过 pivot，已持久 ABORT**：按协议取消 reservation，补偿可重试。

答题的重点是判断所处状态与持久证据，而不是见到 timeout 就写 refund。

### 19.11 故障题 J：relay 崩溃

题目：relay publish 成功，但写 published_at 前崩溃。

答案：重启会再次发布同一 eventId。consumer 必须把去重与业务效果同事务保存；如果第一次成功，第二次无额外效果。将 published_at 改为提前写不能解决，会引入未发出却已标记完成的丢失窗口。

### 19.12 API 题 K：同名方法迁移

题目：只有 Mockito InvocationOnMock 的 getArgumentAt 需要升级，但其他业务类也有同名方法。

答案：按 declaring type / method name / parameter types 匹配，删除第二参数后改名，并检查泛型推断；对无法解析类型的调用先补 classpath / attribution，不做全局正则替换。保留 baseline 与原测试，完成后 clean replay recipe。

### 19.13 自动化题 L：测试绿，但源码没有目标变换

可能原因：测试不检查责任归属、目标输入没有进入 workflow、只生成建议、fixture 依旧执行旧 class、输出文件未被编译。

应增加验证路线：固定输入 → 保存生成 source diff → clean compile 新源码 → 执行原测试 → 检查 amount 真正位于 Movie / 所有高 CC 方法都重测。不能为了满足结构检查去硬编码目标代码。

### 19.14 六个可直接练习的英文短答框架

**Refactoring definition**

> Refactoring changes internal structure to improve maintainability while preserving required observable behavior. I would state the contract first and verify the transformation with tests and structural evidence.

**Metric to diagnosis**

> The metric is a signal rather than a verdict. I would inspect the responsibilities, dependencies, and change history before selecting a refactoring.

**Pattern selection**

> The variation is ___. This pattern places that variation in ___. It localizes ___ changes, at the cost of additional indirection and classes.

**Database migration**

> I would expand the schema, migrate and verify existing data, switch all consumers, and only then contract the old structure using a new Flyway version.

**Distributed failure**

> A timeout does not reveal whether the remote transaction committed. I would use a stable operation identity, inspect the durable decision, and retry or compensate according to that decision.

**Verification**

> I would establish a passing baseline, transform the source, perform a clean build, run the unchanged tests, inspect the generated diff, and remeasure the target smell.

<a id="english-practice"></a>
### 19.15 English-only practice prompts and model answers

以下题干与答案是对应本笔记知识点的**英文改写练习**，不是原试卷，也不是逐字课件引文。先独立用英文回答，再对照答案；不需要死记句式，但必须保留决定结论的条件。

#### E1. Definition and evidence

**Question:** A program passes all its existing tests. Why might it still need refactoring, and what evidence would you provide after the change?

**Model answer:** Passing tests establish evidence about the tested behavior, not the cost of future changes. The program may still have misplaced responsibilities, duplicated knowledge, or excessive coupling. I would identify a specific change problem, apply a small structural transformation, preserve the relevant tests, inspect the source diff, and remeasure the original structural signal. I would also state which risks the tests do not cover.

#### E2. Cyclomatic complexity

**Question:** A method contains two independent if statements. How can it have four combinations of outcomes but cyclomatic complexity three?

**Model answer:** Cyclomatic complexity counts linearly independent control-flow paths, not every combination of branch outcomes. Under decisions plus one, the method has one base path and two decision points, giving CC = 3. Four truth-value combinations do not imply four linearly independent paths. I would state whether short-circuit operators or other constructs are counted separately by the specified tool.

#### E3. Cohesion calculation

**Question:** Three public instance methods access fields as follows: m1 uses {a}, m2 uses {a,b}, and m3 uses {c}. There are no method calls. Compute LCOM1 and TCC, and explain the limitation of the result.

**Model answer:** There are three unordered method pairs. One pair shares a field, so Q = 1; two pairs share no field, so P = 2. LCOM1 = max(0, 2 − 1) = 1. TCC = 1/3 under the direct shared-field rule. These values suggest separate method groups, but field sharing alone does not prove that the methods represent one coherent business responsibility. I would inspect their purpose and expected changes.

#### E4. Interface design

**Question:** Every CoffeeMachine implementation provides one brewing method that only throws an unsupported-operation exception. Diagnose the flaw and propose a behavior-preserving change.

**Model answer:** The interface promises capabilities that some implementations do not meaningfully support, forcing clients to know the concrete machine type. The primary diagnosis is an Interface Segregation Principle violation. I would retain the common capability and extract separate filter-coffee and espresso interfaces. Implementations would expose their supported capabilities, and clients would depend on the capability they require. I would preserve supported brewing behavior and update callers consistently.

#### E5. Pattern selection

**Question:** Why is State an appropriate description of the Movie/Price design, and how would the justification differ for Strategy?

**Model answer:** Movie owns its current classification and delegates charge and point behavior to a Price state. Changing classification changes the behavior of the same Movie object without changing its Java class. State describes this domain condition and its transitions. Strategy would instead emphasize a client or configuration choosing an interchangeable algorithm. The structures can be similar, so runtime replacement alone does not distinguish them; intent and ownership of the choice do.

#### E6. SEMI and target-smell improvement

**Question:** An extraction has the highest cohesion benefit. The original method has CC = 15, the remaining method has CC = 1, and the extracted method has CC = 15. Has it resolved Complex Class?

**Model answer:** No. The extraction has transferred all the complexity into another method in the class. The maximum affected method complexity remains 15 and still exceeds either the course threshold of 10 or the current team threshold of 8. Cohesion benefit and complexity improvement are separate criteria. I would assess other valid candidates and remeasure both the remaining and newly extracted methods after any transformation.

#### E7. Database normalization and migration

**Question:** Does an auto-increment order-item ID violate 2NF? How would you prevent duplicate ticket tiers in an order without breaking an existing API?

**Model answer:** A surrogate key alone does not violate 2NF; normal-form analysis depends on functional dependencies and candidate keys. If the business permits one line per ticket tier per order, I would inspect and reconcile existing duplicate pairs, retain the current ID if clients depend on it, and add UNIQUE(order_id, ticket_tier_id). I would use a new migration, preserve quantities and meaning, and verify both populated-database upgrades and fresh installations.

#### E8. User-service extraction

**Question:** After extracting User Service, how can the monolith identify an authenticated buyer without querying the user database on every checkout request?

**Model answer:** User Service issues a signed JWT containing the user identity and relevant claims. The monolith verifies the signature and expiry locally, creates its authenticated principal, and reads the user ID from that principal. This reduces per-request coupling to User Service availability. The payload is readable, claims can become stale, and a shared HMAC key creates signing and rotation obligations. The data owner must still enforce authorization; authentication is not blanket access.

#### E9. Unknown outcomes and the commit boundary

**Question:** The owner has durably committed the paid order, but inventory confirmation times out. Should the service release the seats and return a checkout failure?

**Model answer:** In the current A5 protocol, no. A known COMMIT is an irreversible decision for recovery: the service preserves the purchase, replays the stored success, and retries confirmation. Releasing seats could let another buyer purchase inventory already backing the paid order. If the owner commit outcome itself is unavailable, that is a different case: the outcome is unknown, and a keyed retry must consult the durable result rather than invent success or abort.

#### E10. Transactional outbox

**Question:** A relay publishes an outbox event and crashes before marking it delivered. What happens on recovery, and what must the consumer guarantee?

**Model answer:** The relay may publish the same event again, so the protocol provides at-least-once delivery rather than inherently exactly-once delivery. The consumer must recognize the same event ID and avoid a second business effect. Its deduplication record and business update should commit in the same local transaction. Marking the event delivered before publishing would instead create a loss window. The outbox makes business state and delivery intent atomic, not the remote receipt instantaneous.

#### E11. API migration and typed matching

**Question:** Why is a global replacement of getArgumentAt with getArgument insufficient for the historical Mockito migration?

**Model answer:** Other classes may declare an unrelated method with the same name, and the Mockito signature also changes from an index plus Class argument to an index alone. I would match the declaring type and parameter types, remove the correct argument, rename the call, and inspect generic type inference. Missing type attribution can cause missed matches. I would establish the old baseline, review the diff, run unchanged tests, and replay the recipe on a clean checkout.

#### E12. Frozen repository and verification

**Question:** Main must depend on a repository abstraction, but LegacyRepository is frozen. Why use an object adapter, and how would you verify the result?

**Model answer:** An object adapter implements the interface expected by Main while holding and delegating to the unchanged LegacyRepository. Adding implements to the frozen class would violate the constraint. Main's business entry point can accept the interface, making a fake repository substitutable in tests. I would characterize current results, including legal random outcomes, verify that the frozen file has no diff, compile and run the unchanged relevant tests, and inspect the new dependency direction.

#### E13. Reading the current repository accurately

**Question:** The core FeatureEnvy detector can flag a single external call. Why might the current team driver decline to transform that method?

**Model answer:** Detection and automatic transformation use different gates. The current driver additionally requires at least two calls to an eligible production-source class, skips static methods and constructors, and excludes interfaces and test classes as destinations. A one-call wrapper may be intentional delegation. Therefore a detector report is a candidate signal, while the driver chooses a narrower set of supported transformations. I would state the repository version and rule being discussed.

<a id="sources"></a>
## 20. 资料索引与代码阅读路线

### 20.1 课件覆盖表

文中的 `[Sxx]` 均指本地 PDF。页码统一使用 **PDF 的物理页序（从 1 开始）**，不依赖课件内部偶尔错位的文字页码。

| 编号 | 材料 | 本文对应章节 |
| --- | --- | --- |
| [S01] | Software Refactoring Introduction | 1、2、17 |
| [S02] | Refactoring Types and Tactics | 2、4 |
| [S03] | System Degradation | 2、3、4 |
| [S04] | Design Patterns | 5 |
| [S05] | System Design | 8、17 |
| [S06] | Design Flaws and TicketNoobie Introduction | 3、5、11 |
| [S07] | Software Metrics | 6 |
| [S08] | TicketNoobie - Design Flaws | 10、11 |
| [S09] | Intro to Group Project | 4、9 |
| [S11] | Code Smells - From Metrics to Detectors | 6、7、8、19 |
| [S12] | API Refactoring | 15 |
| [S13] | Spec Driven Refactoring | 5、15、16 |
| [S14] | TicketNoobie and Distributed Transaction | 12、13、14 |
| [S15] | Final Review | 1、18，作为全篇主线 |

slides 当前没有编号 10 的课件，本文不补造其内容。

### 20.2 项目文档与规格

| 链接 | 用途 / 证据层次 |
| --- | --- |
| [G-SPEC] | Group Project/Spec.docx：较明确的项目要求，含本地 LLM、threshold=8 初始值、两个例子与验证规则 |
| [G-HEURISTICS] | Complex Class / Feature Envy 的流程伪代码；不是完整可执行工具 |
| [G-PAPER] | SEMI 论文；§3 讲候选、分组、benefit，结合课件的笔误提醒阅读 |
| [T-FLAWS] | 早期设计缺陷 DOCX；范式判断应结合新版 S08 的纠正 |
| [T-DATAFLOW] | 原始单体数据流笔记；不是当前 A5 部署拓扑 |
| [T-USER-PLAN] | 早期 User Service 计划；含未更新设想 |
| [T-USER-STEPS] | User Service 十个 Set 的具体提取步骤 |
| [T-README] | 当前 A5 架构、运行方式与已记录限制 |
| [T-DESIGN] | A5 Set 3 设计契约；部分后续 refine 要看代码与阶段记录 |
| [T-SPECS] | 当前 OpenSpec capabilities 目录，按能力组织需求 |
| [T-WORKFLOW-SPEC] | Order+Payment workflow 的英文 SHALL / WHEN / THEN 原始规格，可用于对照事务与恢复术语 |
| [T-SET11] / [T-SET12] | 历史验证与最终 gate 记录，不是本次执行日志 |

### 20.3 RefactoringTool 最短代码阅读路线

按此顺序读，可以从入口跟到机制，再回到验证：

1. [R-README] → [R-ENGINE]：参数与流水线，注意报告过滤发生的阶段。
2. [R-CC] → [R-TCC] → [R-LOC]：度量到底怎么算。
3. [R-DETECTORS]：核对七个规则与注册层次。
4. [R-MOVIE]：明确自动变换的原始输入与 amount 责任。
5. [F-FINDER] → [F-RANKER] → [F-EXTRACT]：SEMI 候选、分组与改写协调。
6. [F-COMPLEX] / [F-ENVY] → [F-MOVER]：复杂度闭环和 Extract→Move 交接。
7. [F-ENGINE] → [F-PARAMS] → [F-DRIVER]：当前已通过 refactor 选项接入变换；区分核心 detector、driver 的候选筛选与最终验证。

### 20.4 TicketNoobie 最短代码阅读路线

1. [T-V1] / [T-V3]：原始 FK、冗余事实与业务约束。
2. [T-ROLES] / [T-JWT] / [T-USER-CLIENT]：角色建模、可信 principal 与远程代理。
3. [T-WORKFLOW]：checkout / refund 的跨服务控制流程。
4. [T-STORE]：哪些写入与决策在同一个本地事务内。
5. [T-BOUNDARY]：库存、cart、reservation、decision 与 release 去重。
6. [T-RECOVERY] / [T-METADATA]：故障恢复、投影与 outbox。
7. [T-SET11] / [T-SET12]：用故障与并发证据检查设计承诺。

### 20.5 阅读边界与使用方法

本笔记综合课件、规格、关键路径实现及验证记录，没有逐行审计所有 UI、测试和第三方框架；也没有运行示例或替换现有项目代码。复习时优先解释不变量、责任与失败窗口，再用源码入口核对细节。

若代码更新，首先复核：Thresholds、visitor 计数口径、Engine 是否接 workflow、迁移版本、checkout 决策 / 恢复协议和公开契约。**本文的快照与项目历史成绩不能替代未来版本的重新验证。**

<!-- Local reference definitions: absolute paths for this workspace. -->

[S01]: <C:/Users/17192/Desktop/CMU/Courses/18664 Refactor/slides/1. Software_Refactoring_Introduction_Fall_2026.pdf>
[S02]: <C:/Users/17192/Desktop/CMU/Courses/18664 Refactor/slides/2. Refactoring Types and Tactics.pdf>
[S03]: <C:/Users/17192/Desktop/CMU/Courses/18664 Refactor/slides/3. System Degradation.pdf>
[S04]: <C:/Users/17192/Desktop/CMU/Courses/18664 Refactor/slides/4. Design Patterns.pdf>
[S05]: <C:/Users/17192/Desktop/CMU/Courses/18664 Refactor/slides/5. System Design.pdf>
[S06]: <C:/Users/17192/Desktop/CMU/Courses/18664 Refactor/slides/6. Design Flaws and TicketNoobie Introduction.pdf>
[S07]: <C:/Users/17192/Desktop/CMU/Courses/18664 Refactor/slides/7. Software Metrics.pdf>
[S08]: <C:/Users/17192/Desktop/CMU/Courses/18664 Refactor/slides/8. TicketNoobie - Design Flaws.pdf>
[S09]: <C:/Users/17192/Desktop/CMU/Courses/18664 Refactor/slides/9. Intro to Group Project.pdf>
[S11]: <C:/Users/17192/Desktop/CMU/Courses/18664 Refactor/slides/11. Code Smells - From Metrics to Detectors.pdf>
[S12]: <C:/Users/17192/Desktop/CMU/Courses/18664 Refactor/slides/12. API  Refactoring.pdf>
[S13]: <C:/Users/17192/Desktop/CMU/Courses/18664 Refactor/slides/13. Spec Driven Refactoring.pdf>
[S14]: <C:/Users/17192/Desktop/CMU/Courses/18664 Refactor/slides/14. TicketNoobie and Distributed Transaction.pdf>
[S15]: <C:/Users/17192/Desktop/CMU/Courses/18664 Refactor/slides/15. Final Review.pdf>
[G-SPEC]: <C:/Users/17192/Desktop/CMU/Courses/18664 Refactor/Group Project/Spec.docx>
[G-HEURISTICS]: <C:/Users/17192/Desktop/CMU/Courses/18664 Refactor/Group Project/Group Project - Heuristics (2026).pdf>
[G-PAPER]: <C:/Users/17192/Desktop/CMU/Courses/18664 Refactor/Group Project/Identifying_Extract_Method_Refactoring_Opportunities_Based_on_Functional_Relevance.pdf>
[R-README]: <D:/IDEA/JAVA-project/RefactoringTool_Course/README.md>
[R-ENGINE]: <D:/IDEA/JAVA-project/RefactoringTool_Course/src/main/java/cmu/detector/RefactoringEngine.java>
[R-CC]: <D:/IDEA/JAVA-project/RefactoringTool_Course/src/main/java/cmu/detector/ast/visitors/CyclomaticComplexityVisitor.java>
[R-TCC]: <D:/IDEA/JAVA-project/RefactoringTool_Course/src/main/java/cmu/detector/metrics/calculators/type/TCCMetricValueCalculator.java>
[R-LOC]: <D:/IDEA/JAVA-project/RefactoringTool_Course/src/main/java/cmu/detector/metrics/calculators/type/TypeLOCCalculator.java>
[R-DETECTORS]: <D:/IDEA/JAVA-project/RefactoringTool_Course/src/main/java/cmu/detector/smells/detectors>
[R-MOVIE]: <D:/IDEA/JAVA-project/F26-Team2-RefactoringTool/src/test/java/cmu/detector/demo/refactoringexample/domain/Customer.java>
[F-README]: <D:/IDEA/JAVA-project/F26-Team2-RefactoringTool/README.md>
[F-ENGINE]: <D:/IDEA/JAVA-project/F26-Team2-RefactoringTool/src/main/java/cmu/detector/RefactoringEngine.java>
[F-PARAMS]: <D:/IDEA/JAVA-project/F26-Team2-RefactoringTool/src/main/java/cmu/detector/console/ToolParameters.java>
[F-DRIVER]: <D:/IDEA/JAVA-project/F26-Team2-RefactoringTool/src/main/java/cmu/detector/refactoring/workflow/RefactoringDriver.java>
[F-FINDER]: <D:/IDEA/JAVA-project/F26-Team2-RefactoringTool/src/main/java/cmu/detector/refactoring/extract/candidate/SemiCandidateFinder.java>
[F-RANKER]: <D:/IDEA/JAVA-project/F26-Team2-RefactoringTool/src/main/java/cmu/detector/refactoring/extract/ranking/SemiCandidateRanker.java>
[F-EXTRACT]: <D:/IDEA/JAVA-project/F26-Team2-RefactoringTool/src/main/java/cmu/detector/refactoring/extract/ExtractMethodController.java>
[F-COMPLEX]: <D:/IDEA/JAVA-project/F26-Team2-RefactoringTool/src/main/java/cmu/detector/refactoring/workflow/ComplexClassWorkflow.java>
[F-ENVY]: <D:/IDEA/JAVA-project/F26-Team2-RefactoringTool/src/main/java/cmu/detector/refactoring/workflow/FeatureEnvyWorkflow.java>
[F-MOVER]: <D:/IDEA/JAVA-project/F26-Team2-RefactoringTool/src/main/java/cmu/detector/refactoring/move/FeatureEnvyMover.java>
[F-THRESHOLDS]: <D:/IDEA/JAVA-project/F26-Team2-RefactoringTool/src/main/java/cmu/detector/smells/Thresholds.java>
[T-FLAWS]: <C:/Users/17192/Desktop/CMU/Courses/18664 Refactor/TicketN/TicketNoobie - Design Flaws.docx>
[T-DATAFLOW]: <C:/Users/17192/Desktop/CMU/Courses/18664 Refactor/TicketN/[self]TicketNoobie_data_flow.md>
[T-USER-PLAN]: <C:/Users/17192/Desktop/CMU/Courses/18664 Refactor/TicketN/user-service-migration.md>
[T-USER-STEPS]: <C:/Users/17192/Desktop/CMU/Courses/18664 Refactor/TicketN/Refactoring_steps_user_extraction.md>
[T-README]: <D:/IDEA/JAVA-project/tknb_A5/TicketNoobie/README.md>
[T-DESIGN]: <D:/IDEA/JAVA-project/tknb_A5/TicketNoobie/docs/architecture/order-payment-design.md>
[T-SET11]: <D:/IDEA/JAVA-project/tknb_A5/TicketNoobie/docs/architecture/set-11-review.md>
[T-SET12]: <D:/IDEA/JAVA-project/tknb_A5/TicketNoobie/docs/architecture/set-12-review.md>
[T-SPECS]: <D:/IDEA/JAVA-project/tknb_A5/TicketNoobie/openspec/specs>
[T-WORKFLOW-SPEC]: <D:/IDEA/JAVA-project/tknb_A5/TicketNoobie/openspec/specs/order-payment-workflows/spec.md>
[T-V1]: <D:/IDEA/JAVA-project/tknb_A5/TicketNoobie/back-end/monolith/src/main/resources/db/migration/V1__initial_migration.sql>
[T-V3]: <D:/IDEA/JAVA-project/tknb_A5/TicketNoobie/back-end/monolith/src/main/resources/db/migration/V3__add_cart_table.sql>
[T-ROLES]: <D:/IDEA/JAVA-project/tknb_A5/TicketNoobie/back-end/user-service/src/main/resources/db/migration/V3__create_roles_and_user_roles.sql>
[T-JWT]: <D:/IDEA/JAVA-project/tknb_A5/TicketNoobie/back-end/monolith/src/main/java/com/ticketnoobie/filter/JwtAuthenticationFilter.java>
[T-USER-CLIENT]: <D:/IDEA/JAVA-project/tknb_A5/TicketNoobie/back-end/monolith/src/main/java/com/ticketnoobie/client/UserServiceClient.java>
[T-WORKFLOW]: <D:/IDEA/JAVA-project/tknb_A5/TicketNoobie/back-end/order-payment-service/src/main/java/com/ticketnoobie/orderpayment/workflow/WorkflowService.java>
[T-STORE]: <D:/IDEA/JAVA-project/tknb_A5/TicketNoobie/back-end/order-payment-service/src/main/java/com/ticketnoobie/orderpayment/workflow/WorkflowStore.java>
[T-RECOVERY]: <D:/IDEA/JAVA-project/tknb_A5/TicketNoobie/back-end/order-payment-service/src/main/java/com/ticketnoobie/orderpayment/workflow/WorkflowRecovery.java>
[T-BOUNDARY]: <D:/IDEA/JAVA-project/tknb_A5/TicketNoobie/back-end/monolith/src/main/java/com/ticketnoobie/boundary/CheckoutBoundary.java>
[T-METADATA]: <D:/IDEA/JAVA-project/tknb_A5/TicketNoobie/back-end/monolith/src/main/java/com/ticketnoobie/boundary/MetadataBoundary.java>
