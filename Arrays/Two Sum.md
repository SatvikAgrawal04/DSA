### Brute Force

```c++
class Solution {
public:
    vector<int> twoSum(vector<int>& nums, int target) {
        for(int i=0; i<nums.size(); i++) {
            for(int j = i+1; j<nums.size(); j++) {
                if(nums[i] + nums[j] == target){
                    return {i, j};
                }
            }
        }
        return {};
    }
};
```


TC: O(N)^2
SC: O(1)

### Optimized: Hash-Map

```c++
class Solution {
public:
    vector<int> twoSum(vector<int>& nums, int target) {
        unordered_map<int, int> mp;
        for(int i=0; i<nums.size(); i++) {
            int rem = target - nums[i];
            if(mp.find(rem) != mp.end()) {
                return {mp[rem], i};
            }
            mp[nums[i]] = i;
        }
        return {};
    }
};
```

TC: O(n)
SC: O(n)

### Revision Status
- [x] Solved independently
- [x] Can explain the approach without code
- [x] Can implement it again without looking