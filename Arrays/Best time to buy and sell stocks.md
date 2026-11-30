
### Brute Force

```cpp
class Solution {
public:
    int maxProfit(vector<int>& nums) {
        int max_profit = 0;
        for(int i=0; i<nums.size(); i++) {
            int num = nums[i];
            for(int j = i+1; j<nums.size(); j++) {
                int profit = nums[j] - num;
                max_profit = max(profit, max_profit);
            }
        }
        return max_profit;
    }
};
```


TC: O(N)^2
SC: O(1)

### Optimized: Hash-Map

```c++
class Solution {
public:
    int maxProfit(vector<int>& nums) {
        int max_profit = 0;
        int mini = nums[0];
        for(int i=0; i<nums.size(); i++) {
            if(nums[i] < mini) {
                mini = nums[i];
            }
            else {
                int profit = nums[i] - mini;
                max_profit = max(profit, max_profit);
            }
        }
        return max_profit;
    }
};
```

TC: O(n)
SC: O(1)

### Revision Status
- [x] Solved independently
- [x] Can explain the approach without code
- [x] Can implement it again without looking