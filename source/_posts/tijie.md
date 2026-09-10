---
title: 2026暑期牛客多校1 题解
description: 构造，kruskal重构树，MDP，博弈
tags:
 - kruskal重构树
 - 构造
 - MDP
 - 博弈
categories: 
 - 题解
---

## A

- 定位：签到

### 题意

- 给定一个字符串 $s$，判断它是否为“梗语言”。
- 梗语言需同时满足：
  - 长度恰好为 $8$；
  - 第 $1,3,5,7$ 位为辅音（非 `a/e/i/o/u`）；
  - 第 $2,4,6,8$ 位为元音（`a/e/i/o/u`）。
- 若是梗语言则视为已感染，否则为幸存者。
- $1 \le T \le 10^5,\ 1 \le \sum |s| \le 10^6$。

### Sol

$O(1)$ 模拟即可

### Code

```cpp
    int t;
    cin >> t;
    while(t--){
        string s;
        cin >> s;
        if(s.length() != 8){
            no
        }else{
            bool flag1 = 1, flag2 = 0;
            char d[5] = {'a', 'e', 'i', 'o', 'u'};
            for(int i = 0; i < 8; i += 2){
                for(int j = 0; j < 5; j++){
                    if(s[i] == d[j]){
                        flag1 = 0;
                        break;
                    }
                }
                if(!flag1)   break;
            }
            for(int i = 1; i < 8; i += 2){
                flag2 = 0;
                for(int j = 0; j < 5; j++){
                    if(s[i] == d[j]){
                        flag2 = 1;
                    }
                }
                if(!flag2)  break;
            }
            if(flag1 && flag2)
                ok
            else
                no
        }
    }
```

## E

- 定位：签到

## 题意

- 对于 $0$ 到 $n-1$ 的排列 $P$，定义权值：

  $$
  f(P)=\sum_{0\le i<j<n}(P_j-P_i)
  $$

- 给定排列 $P$，输出其权值。
- $1\le n\le 2\times 10^5$。

## Sol

考虑 $P_i$ 对答案的贡献，即 $P_i(2i+1-n)$, $O(n)$ 求和即可.

## Code

```cpp
        i64 n;
        cin >> n;
        vector<i64> a(n + 1);
        i64 ans = 0;
        for(int i = 1; i <= n; i++){
            cin >> a[i];
            ans += (n - i) * (-a[i]) + (i - 1) * a[i];
        }
        cout << ans << endl;
```

## F

- 定位: easy

## 题意

- 对于 $0$ 到 $n-1$ 的排列 $P$，定义权值：

  $$
  f(P)=\sum_{0\le i<j<n}(P_j-P_i)
  $$

- 给定排列 $P$ 及整数 $k,x$（$0\le k,x<n$），要求构造排列 $P'$ 满足：

  1. $P'_k=x$；
  2. $f(P')\equiv f(P)\pmod n$。

- 若有解，输出任意一个 $P'$；否则输出 $-1$。
- $1\le n\le 2\times 10^5$。

## Sol

由 $E$ 题可知 $f(P) = \sum P_i(2i+1-n)$, 初步观察求和式子无果后考虑循环移位构造.

令 $P'$ 为 $P$ 向右循环移位的排列:
$$f(P') = \sum_{i = 0}^{n - 1} P'_i(2i+1-n)=\sum_{i=1}^{n - 1}P_{i-1}(2i+1-n) + (1-n)P_{n-1}$$

$$f(P') - f(P) = (\sum_{i=0}^{n-2}2P_i) + 2(1-n)P_{n-1} = n(n-1) - 2P_{n-1} + 2(1-n)P_{n-1} = n(n-1-2P_{n-1}) \equiv 0 \pmod n$$

所以循环移位之后 $f$ 模 $n$ 意义下不变, 因此我们记原序列出现 $x$ 位置 $k'$, 将排列向右循环移动 $k-k'$ 即可.

复杂度 $O(n)$.

## Code

```cpp
        i64 n, k, x;
        cin >> n >> k >> x;
        vector<int> a(n + 1);
        i64 tmp;
        for(int i = 0; i < n; i++){
            cin >> a[i];
            if(a[i] == x) tmp = i;
        }
        if(tmp <= k){
            for(int i = n - (k - tmp); i < n; i++)
                cout << a[i] << ' ';
            for(int i = 0; i < n - (k - tmp); i++)
                cout << a[i] << " ";
        }else{
            for(int i = tmp - k; i < n; i++)
                cout << a[i] << " ";
            for(int i = 0; i < tmp - k; i++)
                cout << a[i] << " ";
        }
```

## G

- 定位: easy

## 题意

- 给定正整数 $n$，构造不超过 $2n+2$ 个三维点，使得任意两个点之间的欧氏距离 $>\varepsilon$，对每个点都有恰好 $n$ 个点与它的欧式距离在 $(1-\varepsilon,1+\varepsilon)$ 范围内，这里 $\varepsilon=0.01$。有 $T$ 组数据。
- $1\le n\le 100,\ 1\le T\le 100$。

## Sol

一开始想了半天的立体几何后发现根本不可做,在疑惑为什么过了一车子人之后注意到 $\varepsilon=0.01$, 于是想通了是个简单构造.

checker hack 构造.

我们将 $n$ 个点的点集 $S_a$ 聚集在点 $a$ 附近, 另外 $n$ 个点的点集 $S_b$ 聚集在点 $b$ 附近. 令 $a,b$ 距离为 $1$, 那么 $S_a$ 中的点与 $S_b$ 中的点距离近似为 $1$.

具体地, 我们令 $$a=(0,0,0), b = (1,0,0)$$, 令 $$S_{a_i}=(0,\lfloor \frac{i}{10} \rfloor eps, (i \mod 10) eps) , S_{b_i}=(1, \lfloor \frac{i}{10} \rfloor eps, (i \mod 10) eps)$$, $S_a$ 与 $S_b$ 之间距离最大的点差值为 $$(1, \lfloor \frac{n}{10} \rfloor eps, 10 \cdot eps)$$, 且同一点集内相邻两个点最小距离为 $eps$.

令 $eps = \varepsilon + 1e^{-6}$, 满足任意两点之间距离 $>\varepsilon$, 且 $$\sqrt{1^2+(10\cdot eps)^2+(10\cdot eps)^2} \approx 1.0001 < 1 + \varepsilon $$, 符合 checker 要求.

复杂度为 $O(Tn)$.

## Code

```cpp
    int t;
    cin >> t;
    while(t--){
        int n;
        cin >> n;
        cout << 2 * n << endl;
        for(int i = 0; i < n; i++)
            cout << fixed << setprecision(12) << 0 << " "  << 0L + i / 10 * 0.010001 << " " <<  0L + i % 10 * 0.010001 << endl;
        for(int i = 0; i < n; i++)
            cout << fixed << setprecision(12) << 1  << " " << 0L + i / 10 * 0.010001 << " " << 0L + i % 10 * 0.010001 << endl;
    }
```


## J

- 定位: 简单

## 题意

略

## Sol

min-max 博弈。

我们先枚举法国赌神要换的牌，再枚举你要换的牌即可。

时间复杂度 $O((4 \times 14)^2T)$

## Code

略


## C

- 定位：中等

## 题意

给一个 $n \times m$ 的网格，在网格上有一个大鱼吃小鱼的游戏：

* 大鱼不能经过障碍。
* 大鱼可以吃大小不超过自己的鱼。
* 每吃一条鱼，自己的大小增加 $1$。
* 初始时所有格子都是障碍。

依次进行 $q$ 次操作，操作有两种：

1. 在 $(x,y)$ 处放一条大小为 $v$ 的鱼。求在你的控制下，这条鱼最多能吃掉多少条鱼。

   其中，$v$ 不小于之前放入过的所有鱼的大小。

2. 假设可以将格子 $(x,y)$ 处的鱼变大，求至少需要将它增大多少，才能使这条鱼在你的控制下能吃到的鱼数量达到最大值。

$$
1 \le n,m,nm \le 2.5 \times 10^5
$$

## Sol

一道 Kruskal 重构树题目。

对于第一种操作，需要查询放入一条鱼后所形成的新连通块大小，显然可以使用并查集维护。问题的关键在于第二种操作。

假设可以将鱼的大小增加至无穷大，那么它一定能够吃完所在连通块中的所有鱼。因此，问题可以转化为：若要让一条鱼吃完其所在连通块中的所有鱼，至少需要将其初始大小增加多少。

对于这类连通性随阈值单调变化（鱼的大小越大，能到达的区域越大）的题目，一般考虑使用 Kruskal 重构树解决。每进行一次操作 1，就建立一个表示新放入鱼的节点 $p$，令

$$
val[p]=v,
$$

并将与该坐标相邻的不同连通块的根作为 $p$ 的儿子。由于题目保证新加入鱼的大小单调不降，因此重构树中父节点的点权不小于子节点的点权，即整棵树满足大根堆性质。

考虑受控鱼如何从一个子树移动到其父节点。由于重构树满足大根堆性质，当前子树内所有鱼的大小都不大于其根节点的点权，因此可以先吃完子树内的所有鱼，再尝试吃掉父节点所代表的鱼。

令 $siz[x]$ 表示节点 $x$ 的子树中包含多少条鱼，$fa[x]$ 表示 $x$ 的父节点。设受控鱼增大后的初始大小为 $U$，那么在吃完 $x$ 子树中除自身以外的 $siz[x]-1$ 条鱼后，其大小为

$$
U+siz[x]-1.
$$

要继续吃掉父节点所代表的鱼，需要满足

$$
U+siz[x]-1\ge val[fa[x]],
$$

即

$$
U\ge val[fa[x]]-siz[x]+1.
$$

若要让鱼 $x$ 吃完所在连通块中的所有鱼，就需要让它能够沿着重构树从 $x$ 一直移动到当前连通块的根节点。因此，路径上的所有限制都必须满足。

设鱼 $x$ 原本的大小为 $u$，则其所需的最小初始大小为

$$U_{min} = \max{(U, \max_p{(val[fa[p]]-siz[p]+1)})}$$

其中，$p$ 表示从 $x$ 到根节点路径上的节点，且不包含根节点。于是，操作 2 的答案为

$$
U_{\min}-u.
$$

由于我们只需要查询每个点到当前根节点路径上的限制最大值，因此可以使用带权并查集维护。令 $mx[x]$ 表示从 $x$ 到 $fa[x]$ 这一段路径上的最大限制。连接节点 $x$ 与其父节点时，初始化

$$
mx[x]=val[fa[x]]-siz[x]+1.
$$

在并查集路径压缩的过程中，同时更新

$$
mx[x]\leftarrow\max(mx[x],mx[fa[x]]).
$$

这样，在执行完 $find(x)$ 后，$mx[x]$ 就表示从 $x$ 到当前连通块根节点路径上的最大限制。

每次操作最多检查四个相邻格点，并进行常数次并查集操作，因此总时间复杂度为

$$
O(nm)
$$

## Code

```cpp

struct DSU{
    vector<int> f, siz;
    vector<i64> mx;
    int tot;

    DSU() {}
    DSU(int n){
        init(n);
    }
    void init(int n){
        tot = n;
        f.resize(2 * n + 1);
        mx.resize(2 * n + 1);
        iota(f.begin(), f.end(), 0);
        siz.assign(2 * n + 1, 1);
    }

    int find(int x){
        vector<int> pth;
        while(x != f[x]){
            pth.push_back(x);
            x = f[x];
        }
        i64 suf = 0;
        for(int i = pth.size() - 1; i >= 0; i--){
            suf = max(suf, mx[pth[i]]);
            mx[pth[i]] = suf;
            f[pth[i]] = x;
        }
    
        return x;
    }

    bool same(int x, int y){
        return find(x) == find(y);
    }

    bool merge(int x, int y, i64 v){
        x = find(x);
        y = find(y);
        if(x == y)  return 0;
        int z = ++tot;
        f[z] = z, siz[z] = siz[x] + siz[y], mx[z] = 0;
        f[x] = z, mx[x] = v - siz[x] + 1ll;
        f[y] = z, mx[y] = v - siz[y] + 1ll;
        return 1;
    }

    int size(int x){
        return siz[find(x)];
    }

    i64 query(int x){
        find(x);
        return mx[x];
    }
};

int main() {
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int t = 1;
    int d[4][2] = {{1, 0}, {-1, 0}, {0, 1}, {0, -1}};
    while(t--){
        int n, m, q;
        cin >> n >> m >> q;
        auto id = [&](int x, int y){
            return (x - 1) * m + y;
        };
        DSU dsu(n * m);
        vector<i64> val(n * m + 1);
        i64 l = 0;
        while(q--){
            int opt, x, y, v;
            cin >> opt;
            if(opt == 1){
                cin >> x >> y >> v;
                x ^= l, y ^= l;
                val[id(x, y)] = v;
                for(int i = 0; i < 4; i++){
                    if(x + d[i][0] >= 1 && x + d[i][0] <= n && y + d[i][1] >= 1 && y + d[i][1] <= m && val[id(x + d[i][0], y + d[i][1])]){
                        dsu.merge(id(x, y), id(x + d[i][0], y + d[i][1]), v);
                    }
                }
                l = dsu.size(id(x, y)) - 1;
                cout << l << endl;
            }else{
                cin >> x >> y;
                x ^= l, y ^= l;
                l = max(dsu.query(id(x, y)), val[id(x, y)]) - val[id(x, y)];
                cout << l << endl;
            }
        }
    }
    return 0;
}
```

## H

- 定位：中等

## 题意

* Alice 和 Bob 进行 $k$ 轮石头剪刀布游戏。初始各有恰好 $3$ 张牌（R / S / P）。每轮 Alice 先手出牌 → Bob 看到后出牌 → 判定胜负 → 弃牌并各随机补一张牌。Alice 赢得 $3$ 分，平得 $1$ 分，输得 $0$ 分。Alice 要最大化期望总得分，Bob 最小化 Alice 的期望总得分。给定 $k$ 和双方初始手牌，求双方最优策略下 Alice 的最大期望总得分。有 $T$ 组数据。
* $1 \le k \le 10^9$，$1 \le T \le 10^5$。

## Sol

很容易发现决策只和当下状态有关，所以该过程为 MDP。

设状态集合 $\mathcal S$ 为 Alice 和 Bob 当前手牌状态，易得出总状态数为 $\binom{5}{2} \binom{5}{2}=100$ 种。动作集合 $\mathcal A$ 为出牌决策，$a$ 表示 Alice 的出牌，$b$ 表示 Bob 的出牌。预处理出状态转移概率矩阵 $P(s'|s, (a,b))$ 和奖励函数 $R(s,(a,b),s')$，根据 Bellman 最优方程以及先后手博弈可得 $$V^*_n(s) = \max_a \min_b \sum_{s'}P(s'|s, (a,b))[R(s,(a,b),s')+V^*_{n-1}(s')]$$

很明显，该过程不可约，并且由于任一状态都可以通过 1 步回到本身，所以非周期。则值函数差分收敛。

我们令 $T = 1000$, 迭代 $1000$ 次后记录差分值 $V_{1001}(s) - V_{1000}(s)=g$，结果即为 $V_{1000}(s)+(k-1000)g$. 可以证得误差小于 $10^{-6}$ 的容限。

时间复杂度为  $O((100 \times 100 \times 3 \times 3) T)$

## Code

实现太丑 不贴了。

## L

- 定位：中等