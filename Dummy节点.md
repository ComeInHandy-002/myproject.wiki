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

dummy 只是一个工具节点，不属于真实链表。