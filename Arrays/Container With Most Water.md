
## Brute Force

**Approach:**
1. Consider every possible pair of lines using two nested loops.
2. Calculate the area formed by each pair.
3. Keep updating the maximum area.

Formula:

$$
\mathit{Area = \min(height[i], height[j]) \times (j-i)}
$$

```cpp
class Solution {
public:
    int maxArea(vector<int>& height) {
        int n = height.size();
        int max_vol = 0;

        for (int i = 0; i < n; i++) {
            for (int j = i + 1; j < n; j++) {
                int vol = min(height[i], height[j]) * (j - i);
                max_vol = max(max_vol, vol);
            }
        }

        return max_vol;
    }
};
```

- **Time Complexity:** `O(N²)`
- **Space Complexity:** `O(1)`

## Optimal: Two Pointers

**Approach:**
1. Initialize two pointers at the beginning and end of the array.
2. Calculate the area between the two pointers.
3. Update the maximum area.
4. Move the pointer pointing to the smaller height.
5. Repeat until both pointers meet.

Formula:

$$
\mathit{Area = \min(height[i], height[j]) \times (j-i)}
$$

```cpp
class Solution {
public:
    int maxArea(vector<int>& nums) {
        int n = nums.size();
        int i = 0;
        int j = n - 1;
        int max_vol = 0;

        while (i < j) {
            int vol = min(nums[i], nums[j]) * (j - i);
            max_vol = max(vol, max_vol);

            if (nums[j] < nums[i]) j--;
            else i++;
        }

        return max_vol;
    }
};
```

- **Time Complexity:** `O(N)`
- **Space Complexity:** `O(1)`

## Key Insight

Why move the smaller pointer?

- The width between the pointers can only decrease.
- Moving the taller pointer cannot increase the limiting height.
- Moving the shorter pointer gives us a chance to find a taller line and potentially increase the area.

**Remember:** Always move the pointer with the smaller height.

## Complexity Comparison

| Approach | Time | Space |
|---|---|---|
| Brute Force | O(N²) | O(1) |
| Two Pointers | O(N) | O(1) |

## Revision Status

- [x] Solved independently
- [x] Can explain the approach without code
- [x] Can implement it again without looking