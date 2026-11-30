## Concept

Prefix Sum is a technique where we precompute the cumulative sum of elements in an array.

Instead of repeatedly calculating the sum of a subarray, we use a precomputed prefix sum array to get the result in `O(1)` time.

### Formula

For an array `nums`:

$$
\mathit{prefix[i] = prefix[i-1] + nums[i]}
$$

Using a 0-indexed prefix array:

$$
\mathit{prefix[i] = \sum_{j=0}^{i} nums[j]}
$$

## Example

Given:

```cpp
nums = {2, 4, 1, 5, 3}
```

Prefix Sum:

```cpp
prefix = {2, 6, 7, 12, 15}
```

Each element represents the sum of all elements from index `0` to that index.

## Implementation

```cpp
vector<int> buildPrefixSum(vector<int>& nums) {
    int n = nums.size();
    vector<int> prefix(n);

    prefix[0] = nums[0];

    for (int i = 1; i < n; i++) {
        prefix[i] = prefix[i - 1] + nums[i];
    }

    return prefix;
}
```

- **Time Complexity:** `O(N)`
- **Space Complexity:** `O(N)`

## Range Sum Queries

To calculate the sum of elements between indices `L` and `R`:

$$
\mathit{sum(L,R) = prefix[R] - prefix[L-1]}
$$

If `L = 0`:

$$
\mathit{sum(0,R) = prefix[R]}
$$

### Example

Given:

```cpp
nums = {2, 4, 1, 5, 3}
prefix = {2, 6, 7, 12, 15}
```

Find the sum from index `1` to `3`.

$$
\mathit{sum(1,3) = prefix[3] - prefix[0]}
$$

$$
\mathit{sum(1,3) = 12 - 2 = 10}
$$

- **Time Complexity per Query:** `O(1)`
- **Preprocessing Time:** `O(N)`

## Optimized Implementation: Prefix Sum with Extra Zero

A cleaner implementation uses a prefix array of size `N + 1`.

Here, `prefix[i]` stores the sum of the first `i` elements.

```cpp
vector<int> buildPrefixSum(vector<int>& nums) {
    int n = nums.size();
    vector<int> prefix(n + 1, 0);

    for (int i = 0; i < n; i++) {
        prefix[i + 1] = prefix[i] + nums[i];
    }

    return prefix;
}
```

Range sum query:

```cpp
int rangeSum(vector<int>& prefix, int L, int R) {
    return prefix[R + 1] - prefix[L];
}
```

This avoids handling the special case when `L = 0`.

## Common Applications

1. Range Sum Queries
2. Subarray Sum Equals K
3. Equilibrium Index / Pivot Index
4. Product of Array Except Self (prefix and suffix products)
5. 2D Matrix Range Sum Queries
6. Counting subarrays with a given sum

## Important Pattern: Prefix Sum + Hash Map

For problems like **Subarray Sum Equals K**, maintain a running prefix sum and use a hash map to count previously encountered prefix sums.

The key observation:

$$
\mathit{prefixSum - previousPrefixSum = K}
$$

Rearranging:

$$
\mathit{previousPrefixSum = prefixSum - K}
$$

This allows us to count valid subarrays efficiently.

## Complexity Summary

| Operation | Time Complexity |
|---|---|
| Build Prefix Array | O(N) |
| Range Sum Query | O(1) |
| Multiple Range Queries | O(Q) after preprocessing |
| Total | O(N + Q) |

## Key Takeaways

- Prefix sums store cumulative sums.
- Preprocessing takes `O(N)`.
- Range sum queries take `O(1)`.
- Use an extra zero at the beginning to simplify range calculations.
- Prefix Sum + Hash Map is a very common DSA interview pattern.

## Revision Status

- [ ] Understand the prefix sum concept
- [ ] Can implement prefix sum without looking
- [ ] Can solve range sum queries
- [ ] Understand Prefix Sum + Hash Map