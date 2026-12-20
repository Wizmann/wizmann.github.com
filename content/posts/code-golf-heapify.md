---
title: "Code Golf - Heapify"
date: 2015-08-01T00:00:00+08:00
slug: "code-golf-heapify"
tags:
  - "code golf"
aliases:
  - "/code-golf-heapify.html"
---

```cpp
void heapify(vector<int>& vec) {
    int n = vec.size();
    for (int a = 0, b = 1; b - 1 < n; a = b, b <<= 1) {
        nth_element(vec.begin() + a, vec.begin() + b, vec.end());
    }
}
```

You can implement a "heapify" by only four lines of code. And the time complexity is `O(n)`.

