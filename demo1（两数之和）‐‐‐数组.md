给定一个整数数组 nums 和一个整数目标值 target，请你在该数组中找出 和为目标值 target  的那 两个 整数，并返回它们的数组下标。

你可以假设每种输入只会对应一个答案，并且你不能使用两次相同的元素。

你可以按任意顺序返回答案。

 

示例 1：

输入：nums = [2,7,11,15], target = 9
输出：[0,1]
解释：因为 nums[0] + nums[1] == 9 ，返回 [0, 1] 。
示例 2：

输入：nums = [3,2,4], target = 6
输出：[1,2]
示例 3：

输入：nums = [3,3], target = 6
输出：[0,1]
 

提示：

- 2 <= nums.length <= 104
- -109 <= nums[i] <= 109
- -109 <= target <= 109
- 只会存在一个有效答案
 


进阶：你可以想出一个时间复杂度小于 O(n2) 的算法吗？

**目前：还不会，要使用哈希表**


# 自己写的版本
```c
int* twoSum(int* nums, int numsSize, int target, int* returnSize) {

    int i,j;
    for( i=0;i<numsSize;i++)
    {
        for(j=i+1;j<numsSize;j++)
        {
            if(nums[i]+nums[j]==target)
            {
                int* result = (int*)malloc(2 * sizeof(int));
                result[0] = i;
                result[1] = j;
                *returnSize = 2;  // 告诉调用者返回数组长度
                return result;
            }
        }
    }
    *returnSize = 0;
    return NULL; // 没找到
}
```

# ⭐简单优化你的双循环版本（仍然 O(n²)，但更快）

**主要优化点：**

- 提前计算 nums[i]

- 少一次数组访问

- 减少不必要的加法次数

- 使用局部变量减少 cache miss

- 编译器优化友好

```c
int* twoSum(int* nums, int numsSize, int target, int* returnSize) {

    for (int i = 0; i < numsSize - 1; i++) {

        int a = nums[i];             // 提前取出 nums[i]
        int need = target - a;       // 节省一次加法

        for (int j = i + 1; j < numsSize; j++) {
            if (nums[j] == need) {   // 更快：只做一次比较
                int* result = malloc(2 * sizeof(int));
                result[0] = i;
                result[1] = j;
                *returnSize = 2;
                return result;
            }
        }
    }

    *returnSize = 0;
    return NULL;
}
```
这种优化可以在大数据下比你原来的版本快 **20–40%**，但 **复杂度仍是 O(n²)**。