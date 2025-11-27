在算法竞赛中，**`carry`（进位）** 是一个高频、基础但极其重要的技巧，主要用于 **模拟手工加法/减法**，尤其在处理 **大整数、链表数字、字符串数字、高精度运算** 等问题时。

下面为你系统总结 **`carry` 在算法竞赛中的核心用法、模板和注意事项**，助你快速掌握！

---

## 🧠 一、什么是 `carry`？

- `carry` 是一个**整型变量**（通常为 `int`），用于记录**当前位运算产生的进位值**。
- 它不是函数！只是一个名字叫 “carry” 的变量。
- 常见于：**加法（进位 carry）、减法（借位 borrow）**。

---

## 🔢 二、典型应用场景

| 场景 | 题目示例 | 是否用 `carry` |
|------|--------|---------------|
| 链表表示的两数相加 | LeetCode 2. Add Two Numbers | ✅ |
| 字符串表示的大数相加 | LeetCode 415. Add Strings | ✅ |
| 二进制字符串相加 | LeetCode 67. Add Binary | ✅ |
| 高精度加法（数组存数字） | 蓝桥杯、CSP 大整数题 | ✅ |
| 模拟计算器/任意进制加法 | ICPC 区域赛 | ✅ |

---

## 🛠 三、通用模板（十进制加法）

### ✅ 核心思想：
> 从**最低位开始**，逐位相加 + 上一位的 `carry`，计算当前位和新的 `carry`。

### 📌 模板代码（C++ / C 风格，适用于大多数语言）：

```cpp
vector<int> add(vector<int>& A, vector<int>& B) {
    vector<int> res;
    int carry = 0;
    int i = 0; // 从最低位开始（若 A[0] 是低位）

    while (i < A.size() || i < B.size() || carry) {
        int sum = carry;
        if (i < A.size()) sum += A[i];
        if (i < B.size()) sum += B[i];

        res.push_back(sum % 10);   // 当前位
        carry = sum / 10;          // 新进位（0 或 1）
        i++;
    }
    return res;
}
```

> 💡 如果输入是**高位在前**（如字符串 `"123"`），需要**反转后再处理**，或从后往前遍历。

---

## 🌐 四、不同题型的具体写法

### 1️⃣ 链表加法（LeetCode 2）
- 链表头 = 个位 → **天然低位在前**
- 直接遍历，无需反转

```cpp
ListNode* addTwoNumbers(ListNode* l1, ListNode* l2) {
    ListNode dummy(0), *cur = &dummy;
    int carry = 0;
    while (l1 || l2 || carry) {
        int sum = carry;
        if (l1) { sum += l1->val; l1 = l1->next; }
        if (l2) { sum += l2->val; l2 = l2->next; }
        cur->next = new ListNode(sum % 10);
        cur = cur->next;
        carry = sum / 10;
    }
    return dummy.next;
}
```

---

### 2️⃣ 字符串加法（LeetCode 415）
- 字符串高位在前 → **从后往前遍历**

```cpp
string addStrings(string num1, string num2) {
    string res = "";
    int i = num1.size() - 1, j = num2.size() - 1;
    int carry = 0;

    while (i >= 0 || j >= 0 || carry) {
        int sum = carry;
        if (i >= 0) sum += num1[i--] - '0';
        if (j >= 0) sum += num2[j--] - '0';
        res += (sum % 10) + '0';
        carry = sum / 10;
    }
    reverse(res.begin(), res.end());
    return res;
}
```

---

### 3️⃣ 二进制加法（LeetCode 67）
- 进制变为 2：`% 2` 和 `/ 2`

```cpp
string addBinary(string a, string b) {
    string res;
    int i = a.size()-1, j = b.size()-1, carry = 0;
    while (i >= 0 || j >= 0 || carry) {
        int sum = carry;
        if (i >= 0) sum += a[i--] - '0';
        if (j >= 0) sum += b[j--] - '0';
        res += (sum % 2) + '0';
        carry = sum / 2;  // 注意：这里是 /2
    }
    reverse(res.begin(), res.end());
    return res;
}
```

---

## ⚠️ 五、竞赛中必须注意的细节

| 陷阱 | 正确做法 |
|------|--------|
| **忘记最后的进位** | 循环条件必须包含 `|| carry` |
| **高位在前未反转** | 字符串/数组需从后往前处理，结果再反转 |
| **进位计算错误** | 十进制：`carry = sum / 10`；二进制：`/ 2`；k 进制：`/ k` |
| **修改原数据** | 尽量只读输入，避免副作用（尤其链表题） |
| **边界：0+0** | 确保能输出 `"0"` 或 `[0]` |

---

## 🎯 六、扩展：任意进制加法（ICPC 风格）

```cpp
// base 进制加法
vector<int> addBase(vector<int> A, vector<int> B, int base) {
    vector<int> res;
    int carry = 0, i = 0;
    while (i < A.size() || i < B.size() || carry) {
        int sum = carry;
        if (i < A.size()) sum += A[i];
        if (i < B.size()) sum += B[i];
        res.push_back(sum % base);
        carry = sum / base;
        i++;
    }
    return res;
}
```

---

## ✅ 七、一句话口诀（背下来！）

> **“从低位开始，加 carry，取模得当前位，整除得新 carry，循环直到无输入且无进位。”**

---

## 📚 推荐练习题（按难度）

| 题目 | 平台 | 类型 |
|------|------|------|
| [Add Two Numbers](https://leetcode.com/problems/add-two-numbers/) | LeetCode | 链表 + carry |
| [Add Strings](https://leetcode.com/problems/add-strings/) | LeetCode | 字符串 + carry |
| [Add Binary](https://leetcode.com/problems/add-binary/) | LeetCode | 二进制 + carry |
| [高精度加法](https://www.acwing.com/problem/content/793/) | AcWing | 数组 + carry |
| [Sum of Two Big Integers](https://codeforces.com/problemset/problem/1800/A) | Codeforces | 字符串处理 |

---

掌握 `carry` 模拟加法，你就拿下了一类**高频、易错、但模板化强**的算法题！  
在竞赛中，这类题往往是 **“稳拿分” 的签到题**，千万别因小失大！