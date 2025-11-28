# 📘 Dummy 节点（哑节点）链表笔记

## 1. 什么是 Dummy 节点？

Dummy 节点（哑节点 / 虚拟头结点）是一个不存放有效数据的辅助节点。它的作用是让链表处理变得更简单、更统一。

**示例：**
```c
ListNode* dummy = (ListNode*)malloc(sizeof(ListNode));
dummy->next = NULL;
ListNode* p = dummy;
```

---

## 2. 为什么要使用 Dummy 节点？
### ✅ 2.1 避免"头结点特殊处理"
没有 dummy：

```c
if (head == NULL) head = newNode;
else head->next = newNode;
```

使用 dummy 后：

```c
tail->next = newNode;
tail = tail->next;
```

### ✅ 2.2 防止丢失链表头指针
所有插入都是：

```c
tail = tail->next;
```

而真正的头节点始终是：

```c
dummy->next
```

头不会丢。

### ✅ 2.3 统一返回链表头
不用复杂判断谁是最终 head，只要：

```c
return dummy->next;
```

### ✅ 2.4 极大简化链表题的代码和边界处理

dummy 在以下题目非常常用：

- 合并两个有序链表（mergeTwoLists）

- 删除节点

- 删除倒数第 N 个节点

- 分隔链表

- 反转链表的一部分（区间反转）

- 合并 K 个链表

---

## 3. Dummy 节点的标准模板（C/C++）
### 📌 C 语言：
```c
struct ListNode* dummy = malloc(sizeof(struct ListNode));
dummy->next = NULL;
struct ListNode* tail = dummy;
```

### 📌 C++ 语言：
```c
ListNode* dummy = new ListNode();
ListNode* tail = dummy;
```

---

## 4. Dummy 节点典型应用
### ✔ 4.1 合并两个有序链表（经典示例）
```c
struct ListNode* mergeTwoLists(struct ListNode* list1, struct ListNode* list2) {
    struct ListNode* dummy = malloc(sizeof(struct ListNode));
    dummy->next = NULL;
    struct ListNode* r = dummy;

    while (list1 && list2) {
        if (list1->val <= list2->val) {
            r->next = list1;
            list1 = list1->next;
        } else {
            r->next = list2;
            list2 = list2->next;
        }
        r = r->next;
    }

    r->next = list1 ? list1 : list2;

    struct ListNode* head = dummy->next;
    free(dummy);
    return head;
}
```

### ✔ 4.2 删除链表中所有值为 val 的节点
```c
ListNode* removeElements(ListNode* head, int val) {
    ListNode* dummy = new ListNode();
    dummy->next = head;

    ListNode* p = dummy;
    while (p->next) {
        if (p->next->val == val) {
            ListNode* tmp = p->next;
            p->next = tmp->next;
            delete tmp;
        } else {
            p = p->next;
        }
    }

    return dummy->next;
}
```

### ✔ 4.3 删除倒数第 N 个节点（防止删到头节点）
```c
ListNode* removeNthFromEnd(ListNode* head, int n) {
    ListNode* dummy = new ListNode();
    dummy->next = head;

    ListNode* fast = dummy;
    ListNode* slow = dummy;

    while (n--) fast = fast->next;
    fast = fast->next;

    while (fast) {
        fast = fast->next;
        slow = slow->next;
    }

    ListNode* del = slow->next;
    slow->next = slow->next->next;
    delete del;

    return dummy->next;
}
```

---

## 5. Dummy 节点的优点总结（背诵版）

### Dummy 节点让链表操作更简单：

- 不需要处理头结点的特殊情况

- 不会丢失链表头指针

- 所有插入和删除操作逻辑统一

- 最终只需返回 dummy->next

链表题：**能用 dummy 就必须用 dummy。**

---

## 6. Dummy 节点图解（简化理解）
```text
dummy → [空] → node1 → node2 → ...
            ↑
         真实头结点
```



## 🧠 **彻底搞懂 `dummy` 节点的两种用法**

在链表操作中，`dummy`（哨兵/哑节点）是一个常用技巧，但它的**生命周期和内存分配方式**取决于它在程序中的**角色**。关键在于：**它是否属于最终链表的一部分？**

---

### ✅ **场景 1：临时哨兵（推荐用于算法题）**
> **典型用途**：LeetCode、面试题（如 `addTwoNumbers`, `mergeTwoLists`）

```c
struct ListNode dummy = {0, NULL}; // 栈上创建
struct ListNode* tail = &dummy;
// ... 构建新链表，tail->next 指向堆上节点
return dummy.next; // 返回真正的头节点
```

| 特性 | 说明 |
|------|------|
| **是否属于链表** | ❌ 否（仅辅助指针操作） |
| **是否需要 malloc** | ❌ 否（栈变量，函数结束自动销毁） |
| **返回值** | `dummy.next`（指向第一个有效节点） |
| **优点** | 避免处理空链表或头节点插入的边界情况 |
| **安全吗？** | ✅ 安全！因为返回的是堆上节点，`dummy` 只是局部变量 |

> 💡 **核心思想**：`dummy` 是“工具人”，任务完成就消失，不参与最终数据结构。

---

### ✅ **场景 2：永久头节点（用于数据结构实现）**
> **典型用途**：自己实现链表库、教材中的“带头结点链表”

```c
struct ListNode* dummy = (struct ListNode*)malloc(sizeof(struct ListNode));
dummy->val = 0;        // 通常无意义
dummy->next = NULL;    // 真正的数据从 next 开始
// ... 后续所有操作都基于 dummy
// 整个链表 = dummy + 后续节点
```

| 特性 | 说明 |
|------|------|
| **是否属于链表** | ✔️ 是（链表的第一个节点，即 head） |
| **是否需要 malloc** | ✔️ 是（必须堆分配，否则函数返回后失效） |
| **返回值 / 使用方式** | 直接使用 `dummy` 作为链表头 |
| **优点** | 统一插入/删除逻辑，无需特殊处理首节点 |
| **注意** | 释放链表时要 `free(dummy)` |

> 💡 **核心思想**：`dummy` 就是 `head`，是链表的正式成员，只是不存有效数据。

---

### 🔍 **为什么容易混淆？**

- **命名习惯不同**：
  - 算法题作者称临时哨兵为 `dummy`
  - 数据结构教材称头节点为 `head`，但有些教程也叫它 `dummy`
- **代码看起来相似**，但语义完全不同

> ✅ **一句话区分**：
> > **看 `dummy` 是否出现在最终返回的链表中**。
> > - 如果返回 `dummy->next` → 临时哨兵（不用 malloc）
> > - 如果返回 `dummy` 本身 → 头节点（必须 malloc）

---

### 🛠 实践建议

| 场景 | 推荐写法 |
|------|--------|
| **刷题 / 面试 / 函数内构建新链表** | 用 **栈上 dummy**（场景 1）✅ |
| **实现链表 ADT（如 ListInsert, ListDelete）** | 用 **堆上 dummy 作为 head**（场景 2）✅ |
| **避免** | 在函数内 `malloc` 一个 dummy 又只返回 `dummy->next` → 内存泄漏！❌

---

### ⚠️ 常见错误示例（不要这样做！）

```c
// 错误：malloc 了 dummy，却只返回 next，导致内存泄漏！
struct ListNode* dummy = malloc(sizeof(struct ListNode));
// ... 构建链表
return dummy->next; // ❌ dummy 无法被 free！
```

正确做法（算法题）：
```c
struct ListNode dummy = {0, NULL}; // 栈上
// ...
return dummy.next; // ✅ 无内存管理负担
```

---

你的理解完全正确！这种区分对写出**高效、安全、无泄漏**的链表代码至关重要。👍