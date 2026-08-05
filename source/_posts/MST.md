---
title: 生成树问题
description: 最小生成树、次小生成树、瓶颈生成树、最小瓶颈路、kruskal重构树、最小树形图、最小直径生成树
tags:
 - 图论
 - 最小生成树
 - 次小生成树
 - 瓶颈生成树
 - 最小瓶颈路
 - kruskal重构树
 - 最小树形图
 - 最小直径生成树
categories: 
 - 算法
---

# 最小生成树

定义：
- **无向连通图**的最小生成树（Minimum Spanning Tree, MST） 为边权和最小的生成树。

最大生成树（边权和最大）构建方法和最小生成树同理。

## Kruskal 算法

主要思想：维护一个已经加入生成树的森林集合，贪心地从小到大加入边。

具体步骤：
1. 将边从小到大排序并枚举
2. 
- 若当前边的两点不在同一集合中：将两点加入同一集合，并将两点连边
- 若当前边的两点在同一集合中: 跳过该边
3. 重复 2 直至全部点加入同一集合。

### 模板

```cpp
struct DSU {
    vector<int> fa;
    DSU(int n) : fa(n + 1) {
        iota(fa.begin(), fa.end(), 0);
    }
    int find(int x) {
        while (x != fa[x]) {
            x = fa[x] = fa[fa[x]];
        }
        return x;
    }
    bool merge(int x, int y) { // 设x是y的祖先
        x = find(x), y = find(y);
        if (x == y) return false;
        fa[y] = x;
        return true;
    }
    bool same(int x, int y) {
        return find(x) == find(y);
    }
};
struct Tree {
    using TII = tuple<i64, int, int>;
    int n;
    priority_queue<TII, vector<TII>, greater<TII>> ver;

    Tree(int n) {
        this->n = n;
    }
    void add(int x, int y, i64 w) {
        ver.emplace(w, x, y); // 注意顺序
    }
    i64 kruskal() {
        DSU dsu(n);
        i64 ans = 0;
        int cnt = 0;
        while (ver.size()) {
            auto [w, x, y] = ver.top();
            ver.pop();
            if (dsu.same(x, y)) continue;
            dsu.merge(x, y);
            ans += w;
            cnt++;
        }
        if(cnt < n - 1) return -1;
        return ans;
    }
};
```
### 复杂度

Kruskal复杂度为 $O(M \log M)$, 适用于稀疏图。

## Prim 算法

主要思想：类似 Dijskra 算法，从一个点开始不断加相邻的点。
具体步骤：
1. 维护一个已经加入生成树的点集 $S$，初始加入任意一点
2. 每次选择一条连接 $S$ 与 $V-S$ 的最小权边
3. 重复 2 直至全部点加入 $S$

与 Kruskal 的加边不同，Prim 是加点。

### Code

#### 暴力
```cpp
i64 prim() {
    i64 ans = 0;
    vector<bool> vis(n + 1);
    vector<i64> dis(n + 1, INF);
    dis[1] = 0;
    for(int i = 1; i <= n; i++){
        int u = 0;
        i64 mn = INF;
        for(int j = 1; j <= n; j++){
            if(!vis[j] && dis[j] < mn){
                u = j, mn = dis[j];
            }
        }
        if(!u)  return -1;
        vis[u] = 1;
        ans += dis[u];
        for(auto j : edge[u]){
            if(dis[j.v] > j.w)
                dis[j.v] = j.w;
        }
    }
    return ans;
}
```
#### 二叉堆优化
```cpp
i64 prim(){
    i64 ans = 0;
    int cnt = 0;
    vector<bool> vis(n + 1);
    vector<i64> dis(n + 1, INF);
    using PII = pair<i64, i64>;
    priority_queue<PII, vector<PII>, greater<PII>> pq;
    pq.push({0, 1});
    dis[1] = 0;
    while(!pq.empty()){
    if(cnt >= n)    break;
        auto [d, u] = pq.top();
        pq.pop();
        if(vis[u])  continue;
        vis[u] = 1;
        ans += d;
        cnt++;
        for(auto i : edge[u]){
            if(!vis[i.v] && i.w < dis[i.v]){
                dis[i.v] = i.w;
                pq.push({dis[i.v], i.v});
            }
        }
    }
    if(cnt < n) return -1;
    else    return ans;
}
```

与 Dijskra 算法不同的是，`dis[v]` 维护的是从根到 $v$ 的最小权变，而非最短路径。

### 复杂度

复杂度与 Dijskra 算法相似，暴力的 Prim 算法复杂度为 $O(n^2+m)$, 二叉堆优化的复杂度为 $O((n + m)\log n)$

# Kruskal 重构树

## 构建方法

主体仍是 Kruskal 找最小生成树。只不过在加边的过程中，我们建立一个虚点 $p$，点权 $val_p$ 极为该边的边权，将边的两点作为虚点的两个儿子与虚点 $p$ 相连。

## 性质

由于我们是贪心地从小到大加入边，所以该树是一个大根堆。且对于点 $u,v$，他们在原图中所有简单路径上最大边权的最小值为 Kruskal重构树的 $$val_{lca(u,v)}$$。

显然，$u,v$ 的最近公共祖先是 $u,v$ 第一次连通时加的边，在此之前加的边都比该边小，在此之后加的边都不在 $u,v$ 简单路径上。也就是说是包含 $u,v$ 路径的最大的边。

在解决阈值随着联通性单调改变的问题时，通常需要运用 Kruskal重构树 解决。