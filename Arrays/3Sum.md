### Brute Force

**Approach:** Check every possible triplet using three nested loops. Ensure all three indices are distinct, then sort each valid triplet and insert it into a set to avoid duplicates.

```cpp
class Solution {
public:
    vector<vector<int>> threeSum(vector<int>& nums) {
        set<vector<int>> ans_set;
        int n = nums.size();

        for (int i = 0; i < n; i++) {
            for (int j = 0; j < n; j++) {
                for (int k = 0; k < n; k++) {
                    if (i != j && j != k && i != k) {
                        if (nums[i] + nums[j] + nums[k] == 0) {
                            vector<int> temp = {nums[i], nums[j], nums[k]};
                            sort(temp.begin(), temp.end());
                            ans_set.insert(temp);
                        }
                    }
                }
            }
        }

        return vector<vector<int>>(ans_set.begin(), ans_set.end());
    }
};
```

- **Time Complexity:** O(N³ log M)
- **Space Complexity:** O(M), excluding output.

### Better: Hash Set

**Approach:** Fix the first element and use a set to check whether the required third element has already appeared.

Required element:

$$ \mathit{num = -(nums[i] + nums[j])} $$


```cpp
class Solution {
public:
    vector<vector<int>> threeSum(vector<int>& nums) {
        set<vector<int>> ans_set;
        int n = nums.size();

        for (int i = 0; i < n; i++) {
            set<int> st;

            for (int j = i + 1; j < n; j++) {
                int num = -(nums[i] + nums[j]);

                if (st.find(num) != st.end()) {
                    vector<int> temp = {nums[i], nums[j], num};
                    sort(temp.begin(), temp.end());
                    ans_set.insert(temp);
                } else {
                    st.insert(nums[j]);
                }
            }
        }

        return vector<vector<int>>(ans_set.begin(), ans_set.end());
    }
};
```

- **Time Complexity:** O(N² log N)
- **Space Complexity:** O(N + M), excluding output.

### Optimal: Sorting + Two Pointers

**Approach:**
1. Sort the array.
2. Fix the first element using index i.
3. Initialize two pointers: j = i + 1 and k = n - 1.
4. If the sum is zero, store the triplet and move both pointers.
5. If the sum is less than zero, increment j.
6. If the sum is greater than zero, decrement k.
7. Skip duplicate values to avoid duplicate triplets.

```cpp
class Solution {
public:
    vector<vector<int>> threeSum(vector<int>& nums) {
        int n = nums.size();
        sort(nums.begin(), nums.end());

        vector<vector<int>> ans;

        for (int i = 0; i < n; i++) {
            if (i > 0 && nums[i] == nums[i - 1]) continue;

            int j = i + 1;
            int k = n - 1;

            while (j < k) {
                int num = nums[i] + nums[j] + nums[k];

                if (num == 0) {
                    ans.push_back({nums[i], nums[j], nums[k]});
                    j++;
                    k--;

                    while (j < k && nums[j] == nums[j - 1]) j++;
                    while (j < k && nums[k] == nums[k + 1]) k--;
                } else if (num < 0) {
                    j++;
                } else {
                    k--;
                }
            }
        }

        return ans;
    }
};
```

- **Time Complexity:** O(N²)
- **Space Complexity:** O(1) auxiliary space, excluding output and sorting stack space.

## Revision Status

- [ ] Solved independently
- [x] Can explain the approach without code
- [ ] Can implement it again without looking