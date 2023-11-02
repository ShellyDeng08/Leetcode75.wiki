## 334. Increasing Triplet Subsequence
**Difficulty**: Medium

### 思路：
使用两个变量`min`和`second`来跟踪当前最小值和第二小的值。当遍历数组时，如果找到一个数大于`second`，则意味着存在长度为3的增长子序列。

### 代码：
```go
func increasingTriplet(nums []int) bool {
    min, second := math.MaxInt32, math.MaxInt32
    for _, num := range nums {
        if num <= min {
            min = num
        } else if num <= second {
            second = num
        } else {
            return true
        }
    }
    return false
}
