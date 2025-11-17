# 📘 栈（Stack）学习笔记

---

## 1️⃣ 栈的定义与特点

**栈（Stack）** 是一种仅允许**在一端进行插入与删除**的线性数据结构。  
该端称为**栈顶（Top）**，另一端称为**栈底（Bottom）**。

| 特性 | 描述 |
|------|------|
| 结构形式 | 线性结构 |
| 操作受限 | 只能在栈顶操作 |
| 操作方式 | LIFO（后进先出） |
| 基本操作 | Push、Pop、GetTop、Empty |

📌 **生活类比**：  
像弹匣、杯子叠放、盘子堆 — 先放进去的在最下面，最后放的最先拿出。

---

## 2️⃣ 顺序栈（数组实现）

### 🔹 栈顶指针 top 的含义

| 状态 | top 值 |
|------|--------|
| 栈空 | `top == -1` |
| 栈满 | `top == MaxSize - 1` |
| 栈顶元素 | `data[top]` |

### 🔹 Push（压栈）图解

```text
Before: top=1   [10, 20, ?, ?, ?]
Push 30 -> top=2
After:           [10, 20, 30, ?, ?]
```

**执行顺序**：
1. `top++`
2. `data[top] = x`

### 🔹 Pop（弹栈）图解

```text
Before: top=2 [10, 20, 30, ?, ?]
Pop -> x=30 → top=1
After: [10, 20, ?, ?, ?]
```


### 🔹 顺序栈完整 C 代码

```c
#define MaxSize 50
typedef int ElemType;

typedef struct {
    ElemType data[MaxSize];
    int top;
} SqStack;

// 初始化栈
void init_stack(SqStack &s) {
    s.top = -1;
}

// 判断栈是否为空
bool stack_empty(SqStack s) {
    return s.top == -1;
}

// 压栈操作
bool push(SqStack &s, ElemType x) {
    if (s.top == MaxSize - 1)
        return false;
    s.data[++s.top] = x;
    return true;
}

// 弹栈操作
bool pop(SqStack &s, ElemType &x) {
    if (stack_empty(s))
        return false;
    x = s.data[s.top--];
    return true;
}

// 获取栈顶元素
bool get_top(SqStack s, ElemType &x) {
    if (stack_empty(s))
        return false;
    x = s.data[s.top];
    return true;
}
```

---

## 3️⃣ 链栈（链表实现）
链栈与链表类似，但**只能在表头操作**，因此效率更高。

### 🔹 链栈 vs 普通链表

| 项目 | 链表 | 链栈 |
|------|------|------|
| 插入位置 | 任意 | 仅头部 |
| 删除位置 | 任意 | 仅头部 |
| 用法特性 | 通用存储 | LIFO |

***

### ⭐ 不带头结点链栈（推荐）

**特点**：S 指针永远指向栈顶节点

#### ✔ 栈结构
```c
typedef struct LinkNode {
    ElemType data;
    struct LinkNode *next;
} LinkNode, *LinkStack;
```
#### ✔ 初始化
```c
void init_stack(LinkStack &S) {
    S = NULL;
}
```

##### ✔ Push（头插法）
```c
bool push(LinkStack &S, ElemType x) {
    LinkNode *p = (LinkNode *)malloc(sizeof(LinkNode));
    p->data = x;
    p->next = S;
    S = p;
    return true;
}
```

#### ✔ Pop（关键步骤）
```c
bool pop(LinkStack &S, ElemType &x) {
    if (S == NULL) return false;
    LinkNode *p = S;
    x = p->data;
    S = p->next;
    free(p);
    return true;
}
```


#### 📌 注意：p 不需要 malloc，因为它只用来接收将要删除的节点地址。
### ⭐ 带头结点链栈（不推荐）
**核心区别：**
|项目|不带头结点|带头结点|
|-----|------|------|
|栈顶指针|S 本身|S->next|
|实现复杂度|简单|稍复杂|

---

## 4️⃣ 顺序栈 vs 链栈对比总结表

| 特性 | 顺序栈 | 链栈 |
|------|--------|------|
| 是否需预设大小 | 是 | 否 |
| 是否容易溢出 | 容易（满栈） | 不会（除内存不足） |
| 访问速度 | 快（数组） | 略慢 |
| 存储方式 | 连续内存 | 离散内存 |
| 推荐场景 | 个数固定 | 动态变化 |

---

## 5️⃣ 常见错误 & Bug 示范

| 错误写法 | 问题 |
|----------|------|
| `s.data[s.top++] = x` | 栈顶下标错位 |
| `free(s)` | 不能释放整个栈 |
| `p->next = s->next; s = p;`（带头结点） | 栈顶指针错误 |
| `srand(time(NULL))` 在循环中使用 | 随机数重复 |

---

## 6️⃣ 记忆口诀（独家）
```text
顺序栈：
    空-1 满Max-1
    进++ 出--
链栈：
    建点→连头→改顶
    弹栈：存→断→放
