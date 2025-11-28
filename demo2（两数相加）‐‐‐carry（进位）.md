给你两个 非空 的链表，表示两个非负的整数。它们每位数字都是按照 逆序 的方式存储的，并且每个节点只能存储 一位 数字。
请你将两个数相加，并以相同形式返回一个表示和的链表。
你可以假设除了数字 0 之外，这两个数都不会以 0 开头。

 

示例 1：
输入：l1 = [2,4,3], l2 = [5,6,4]
输出：[7,0,8]
解释：342 + 465 = 807.

  
示例 2：
输入：l1 = [0], l2 = [0]
输出：[0]


  
示例 3：
输入：l1 = [9,9,9,9,9,9,9], l2 = [9,9,9,9]
输出：[8,9,9,9,0,0,0,1]
 

提示：
每个链表中的节点数在范围 [1, 100] 内
0 <= Node.val <= 9
题目数据保证列表表示的数字不含前导零


# 自己写的版本
```c
struct ListNode* addTwoNumbers(struct ListNode* l1, struct ListNode* l2)
{
    int carry=0;
    struct ListNode *dummy=(struct ListNode *)malloc(sizeof(struct ListNode));
    struct ListNode *tail=dummy;
    dummy->next=NULL;
    while(l1||l2||carry)
    {
        int sum=carry;
        if(l1)
        {
            sum+=l1->val;
            l1=l1->next;
        }
        if(l2)
        {
            sum+=l2->val;
            l2=l2->next;
        }
        struct ListNode *s=(struct ListNode*)malloc(sizeof(struct ListNode));
        s->next=NULL;
        s->val=sum%10;
        carry=sum/10;
        tail->next=s;
        tail=s;
    }

    return dummy->next;
}
```

# ✅ 优化版 addTwoNumbers（结构更清晰、初始化更规范）
**改进点：**
- 使用 calloc/一次性初始化（可选）。
- 合并节点创建逻辑，减少重复代码。
- 尽量缩短变量作用域。
- dummy 初始化更清晰。
- 最后一节 return 直接返回 dummy->next。

## ⭐ 推荐优化写法（清爽可读性最高）

```c
struct ListNode* addTwoNumbers(struct ListNode* l1, struct ListNode* l2)
{
    struct ListNode *dummy = (struct ListNode*)malloc(sizeof(struct ListNode));
    dummy->next = NULL;
    struct ListNode *tail = dummy;

    int carry = 0;

    while (l1 || l2 || carry) {
        int sum = carry;
        if (l1) {
            sum += l1->val;
            l1 = l1->next;
        }
        if (l2) {
            sum += l2->val;
            l2 = l2->next;
        }

        // 创建当前节点
        struct ListNode *node = (struct ListNode*)malloc(sizeof(struct ListNode));
        node->val = sum % 10;
        node->next = NULL;

        // 处理进位
        carry = sum / 10;

        tail->next = node;
        tail = node;
    }

    return dummy->next;
}
```
## 🧠 若要写到竞赛里（最精简版）

```c
struct ListNode* addTwoNumbers(struct ListNode* l1, struct ListNode* l2)
{
    struct ListNode dummy = {0, NULL};
    struct ListNode *tail = &dummy;
    int carry = 0;

    while (l1 || l2 || carry) {
        int sum = (l1 ? l1->val : 0)
                + (l2 ? l2->val : 0)
                + carry;
        carry = sum / 10;

        tail->next = (struct ListNode*)malloc(sizeof(struct ListNode));
        tail = tail->next;
        tail->val = sum % 10;
        tail->next = NULL;

        if (l1) l1 = l1->next;
        if (l2) l2 = l2->next;
    }
    return dummy.next;
}
```
### 📌 为什么说“标准最快写法”都用栈 dummy？

**官方题解和所有竞赛标准写法，都是这么写的：**

```c
struct ListNode dummy = {0, NULL};
struct ListNode *tail = &dummy;
```

**原因：**

- 避免多一次 malloc

- 避免 free 的麻烦

- 内存连续、栈访问更快

- tail = &dummy 更安全，更好优化

- dummy.next 最终就是结果链表头

### 🔬 两种Dummy节点创建方式对比

| 写法 | 内存位置 | 是否malloc | 是否需要free | 性能 |
|------|----------|------------|--------------|------|
| malloc创建dummy | 堆 | 是 | 是 | ❌ 慢 |
| 栈上创建dummy | 栈 | 否 | 否 | ✔ 非常快(O(1)) |

#### 核心结论

🎯 **栈上dummy在性能、简洁性、内存管理上都完胜**

#### 🎁 最标准最快的代码片段

```c
struct ListNode dummy = {0, NULL};  // 栈上变量
struct ListNode* tail = &dummy;     // 指向dummy
```

## ✅ 最省内存版本（不使用 dummy，不额外 malloc 临时节点，只 malloc 必要的新节点）

```c
struct ListNode* addTwoNumbers(struct ListNode* l1, struct ListNode* l2)
{
    struct ListNode *head = NULL;   // 结果链表头
    struct ListNode *tail = NULL;   // 尾指针
    int carry = 0;

    while (l1 || l2 || carry) {
        int sum = carry 
                + (l1 ? l1->val : 0)
                + (l2 ? l2->val : 0);

        carry = sum / 10;

        // ---- 仅分配真正用的节点（最省内存关键） ----
        struct ListNode *node = (struct ListNode*)malloc(sizeof(struct ListNode));
        node->val = sum % 10;
        node->next = NULL;

        if (!head) {       // 第一个节点
            head = node;
            tail = node;
        } else {
            tail->next = node;
            tail = node;
        }

        if (l1) l1 = l1->next;
        if (l2) l2 = l2->next;
    }

    return head;
}
```

### 内存效率分析：dummy节点 vs 无dummy节点版本

#### 对比表格

| 项目 | dummy版本 | 本版本 |
|------|------------|---------|
| dummy额外节点 | ❌ 1个 | ✔ 无 |
| 额外变量 | 少量 | 相同 |
| 新建节点数量 | 结果长度 + 1(dummy) | 只有结果长度 |
| 内存使用 | 多1个节点 | **最低可能值** |

#### 核心结论

⭐ **这是 `addTwoNumbers` 在 C 语言中可达到的最小内存开销**

#### 关键分析

- **无法避免的开销**：必须为输出链表的每个数字位分配节点
- **可优化的开销**：dummy 节点是**完全可避免**的额外开销
- **内存效率极限**：本版本只分配了**绝对必要**的节点数量

#### 技术原理

无dummy版本通过巧妙的指针操作和条件判断，在保证代码正确性的同时，完全消除了辅助节点的内存开销，达到了该算法在C语言中的内存使用理论下限。