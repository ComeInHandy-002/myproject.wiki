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