# 🔤 Strings

This folder contains solutions to LeetCode problems focused on **String Manipulation** and **Two Pointers on Strings**.

---

## 📑 Problem List

| # | Problem Title | Difficulty | Optimal Approach | Time Complexity | Space Complexity | Solution Document |
| :-: | :--- | :-: | :--- | :-: | :-: | :--- |
| 13 | [Roman to Integer](https://leetcode.com/problems/roman-to-integer/) | 🟢 Easy | Left-to-Right Lookahead | $O(n)$ | $O(1)$ | [13. Roman to Integer.md](./13.%20Roman%20to%20Integer.md) |
| 14 | [Longest Common Prefix](https://leetcode.com/problems/longest-common-prefix/) | 🟢 Easy | Horizontal Prefix Matching | $O(S)$ | $O(1)$ | [14. Longest Common Prefix.md](./14.%20Longest%20Common%20Prefix.md) |
| 28 | [Find the Index of the First Occurrence in a String](https://leetcode.com/problems/find-the-index-of-the-first-occurrence-in-a-string/) | 🟢 Easy | Knuth-Morris-Pratt (KMP) / Sliding Window | $O(n + m)$ | $O(m)$ | [28. Find the Index of the First Occurrence in a String.md](./28.%20Find%20the%20Index%20of%20the%20First%20Occurrence%20in%20a%20String.md) |
| 58 | [Length of Last Word](https://leetcode.com/problems/length-of-last-word/) | 🟢 Easy | Reverse Linear Scan | $O(n)$ | $O(1)$ | [58. Length of Last Word.md](./58.%20Length%20of%20Last%20Word.md) |
| 67 | [Add Binary](https://leetcode.com/problems/add-binary/) | 🟢 Easy | Right-to-Left Carry Addition | $O(\max(m, n))$ | $O(\max(m, n))$ | [67. Add Binary.md](./67.%20Add%20Binary.md) |
| 345 | [Reverse Vowels of a String](https://leetcode.com/problems/reverse-vowels-of-a-string/) | 🟢 Easy | Two Pointers (Converging) | $O(n)$ | $O(1)$ | [345. Reverse Vowels of a String.md](./345.%20Reverse%20Vowels%20of%20a%20String.md) |
| 1071 | [Greatest Common Divisor of Strings](https://leetcode.com/problems/greatest-common-divisor-of-strings/) | 🟢 Easy | Euclidean Algorithm on Lengths | $O(m + n)$ | $O(m + n)$ | [1071. Greatest Common Divisor of Strings.md](./1071.%20Greatest%20Common%20Divisor%20of%20Strings.md) |
| 1768 | [Merge Strings Alternately](https://leetcode.com/problems/merge-strings-alternately/) | 🟢 Easy | Two Pointers (Interleaving) | $O(m + n)$ | $O(1)$ | [1768. Merge Strings Alternately.md](./1768.%20Merge%20Strings%20Alternately.md) |
| 2124 | [Check if All A's Appears Before All B's](https://leetcode.com/problems/check-if-all-as-appears-before-all-bs/) | 🟢 Easy | Substring Invariant (`"ba"` Check) | $O(n)$ | $O(1)$ | [2124. Check if All A's Appears Before All B's.md](./2124.%20Check%20if%20All%20A's%20Appears%20Before%20All%20B's.md) |
| 2243 | [Calculate Digit Sum of a String](https://leetcode.com/problems/calculate-digit-sum-of-a-string/) | 🟢 Easy | Iterative Chunk Sum Simulation | $O(n)$ | $O(n)$ | [2243. Calculate Digit Sum of a String.md](./2243.%20Calculate%20Digit%20Sum%20of%20a%20String.md) |
| 2911 | [Minimum Changes to Make K Semi-palindromes](https://leetcode.com/problems/minimum-changes-to-make-k-semi-palindromes/) | 🔴 Hard | Divisor Precomputation & Substring DP | $O(n^3 + k \cdot n^2)$ | $O(n^2)$ | [2911. Minimum Changes to Make K Semi-palindromes.md](./2911.%20Minimum%20Changes%20to%20Make%20K%20Semi-palindromes.md) |
| 2914 | [Minimum Number of Changes to Make Binary String Beautiful](https://leetcode.com/problems/minimum-number-of-changes-to-make-binary-string-beautiful/) | 🟡 Medium | Adjacent Pair Inspection / Greedy | $O(n)$ | $O(1)$ | [2914. Minimum Number of Changes to Make Binary String Beautiful.md](./2914.%20Minimum%20Number%20of%20Changes%20to%20Make%20Binary%20String%20Beautiful.md) |
| 3863 | [Minimum Operations to Sort a String](https://leetcode.com/problems/minimum-operations-to-sort-a-string/) | 🟡 Medium | Boundary Alignment & Greedy Case Analysis | $O(n)$ | $O(1)$ | [3863. Minimum Operations to Sort a String.md](./3863.%20Minimum%20Operations%20to%20Sort%20a%20String.md) |