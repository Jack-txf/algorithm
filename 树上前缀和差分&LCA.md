# Hasee 算法

# 1.树上差分前缀和



```java
根据我们点权的前缀和sum[x] + sum[y] - sum[LCA(x, y)] - sum[fa[LCA(x,y)]]
那么我们点权的差分 则写成 的d[x] ++, d[y] ++, d[LCA(x, y)] --, d[fa[LCA(x, y)]] --;
     
 而同理 对于边权的差分 sum[x] + sum[y] - 2 * sum[LCA(x, y)]
那么我们边权的差分 可以写成 d[x] ++, d[y] ++, d[LCA(x, y)] -= 2;
```



## 1.求和

<center>
    <img src=".\imgs\qiuhe01.png" style="zoom:40%;" />
    <img src=".\imgs\qiuhe02.png" style="zoom:40%;" />
</center>


```c++
#include <iostream>
#include <vector>
#include <algorithm>
#include <string>
#include <cstring>
using namespace std;

typedef long long ll;
const int N = 3e5+5, MOD = 998244353;

ll n, m, dept[N]; // 每个点的深度，从1开始计数 
ll f[N][21]; // i的第2^j个祖先是谁！ 
ll val[N][51]; // 第i个数^j % MOD 是多少 
ll pre[N][51]; // 根节点到i节点，j次方的和 

vector<int> tree[N];
// x ^ y % MOD
ll qmi( ll x, ll y ) {
	ll res = 1;
	while ( y ) {
		if ( y & 1 ) res = res * x % MOD;
		x = x * x % MOD;
		y >>= 1;
	}
	return res;
}
void dfsd( ll cur, ll fa ) {
	dept[cur] = dept[fa] + 1;
	f[cur][0] = fa;
	for ( int i = 1; (1<<i) <= dept[cur]; ++i ) {
		f[cur][i] = f[f[cur][i-1]][i-1];
	}
	// 求这个点深度的k次方
	for ( int i = 1; i <= 50; ++i ) {
		val[cur][i] = qmi(dept[cur]-1, i);
		pre[cur][i] = ( pre[fa][i] + val[cur][i] ) % MOD;
	}
	
	for ( int i = 0; i < tree[cur].size(); ++i ) {
		int to = tree[cur][i];
		if ( to != fa ) {
			dfsd(to, cur);
		}
	}
}

ll lca( int x, int y ) {
	ll res = 0;
	// 假设y为深度更深的 
	if ( dept[x] >  dept[y] ) {
		swap(x, y);
	}
	// y先向上跳
	for ( int i = 20; i >= 0; --i ) {
		if ( dept[x] <= dept[y] - (1<<i) ) {
			y = f[y][i];
		}
	}
	// x y处于同一深度
	if ( x == y ) return x;
	for ( int i = 20; i >= 0; --i ) {
		if ( f[x][i] == f[y][i] ) continue;
		x = f[x][i];
		y = f[y][i];
	}
	return f[x][0];
}

int main()
{
	cin >> n;
	int a, b;
	for ( int i = 1; i < n; ++i ) {
		cin >> a >> b;		
		tree[a].push_back(b);
		tree[b].push_back(a);
	}
	dfsd(1, 0);
	
	cin >> m;
	int x, y, k;
	while ( m-- ) {
		cin >> x >> y >> k;
		int lc = lca(x, y), lcf = f[lc][0];
        // 减法取模要注意！！！！！！！！！！！
		cout << (((pre[x][k] + pre[y][k]) % MOD) - ((pre[lc][k] + pre[lcf][k] ) % MOD) + MOD ) % MOD << endl;
	}
	return 0;
}
```



## 2.点的距离

【树上前缀和、LCA算法】

<img src=".\imgs\dianjuli.png" style="zoom:55%;" />

```c++
```



> 链接：https://www.nowcoder.com/questionTerminal/6dd380c2411841f58fb9baa4ccf88f0d?questionTypes=000100&page=1&onlyReference=false
> 来源：牛客网
>
> 给定一棵树，求树上两点间的距离。 
>
> ##### **输入描述:**
>
> ```
> 第一行两个整数n和m，表示点的个数和询问个数。
> 接下来n-1行，每行三个整数a，b，c，表示a和b有长度为c的边连接。
> 接下来m行，表示有m个询问，a和b，输出a和b的距离。
> n和m的范围[1,10^5];  边的长度不超过10^4.
> ```
>
> ##### **输出描述:**
>
> ```txt
> 对于每个询问输出相应的结果。
> ```
>
> 输入
>
> ```
> 5 4
> 1 2 1
> 1 3 2
> 2 4 3
> 2 5 4
> 1 2
> 2 3
> 4 5
> 3 4
> ```
>
> 输出
>
> ```
> 1
> 3
> 7
> 6
> ```

```java
package review;

import java.util.ArrayList;
import java.util.Scanner;

/**
 * @Description: 边权值前缀和
 * @Author: txf
 * @Date: 2025/3/25
 */
public class 树上前缀和AndLCA {
    static int n, m;
    static int MAXN = 100010;
    static int[] dept = new int[MAXN]; // 表示深度
    static int[] pre = new int[MAXN]; // 表示前缀和数组
    static int[][] lf = new int[MAXN][21]; // lf[i][j]表示i节点的2^j祖先节点
    static ArrayList<Edge>[] g = new ArrayList[MAXN];
    public static void main(String[] args) {
        for ( int i = 0; i < MAXN; ++i ) g[i] = new ArrayList<>(); // 初始化
        Scanner in = new Scanner(System.in);
        n = in.nextInt(); m = in.nextInt(); in.nextLine();
        int a, b, c;
        for ( int i = 1; i < n; ++i ) {
            a = in.nextInt(); b = in.nextInt(); c = in.nextInt(); in.nextLine();
            g[a].add(new Edge(b, c));
            g[b].add(new Edge(a, c));
        }
        // 一遍dfs求出节点的深度和2^j祖先节点
        dept[1] = 1;
        dfs(1, 0);
        // m次询问
        while ( m-- > 0 ){
            a = in.nextInt(); b = in.nextInt(); in.nextLine();
            System.out.println(pre[a] + pre[b] - 2 * pre[Lca(a, b)]);
        }

        in.close();
    }
    // 2.求x, y的最近公共祖先LCA
    static int Lca( int x, int y ) {
        // 保证x是深度较小的
        if ( dept[x] > dept[y] ) {
            int tmp = x;
            x = y;
            y = tmp;
        }
        // y向上跳 -- 跳到x同一高度
        for ( int i = 20; i >= 0; --i ) {
            if ( dept[y] - (1<<i) >= dept[x] ) {
                y = lf[y][i];
            }
        }
        if ( x == y ) return x;
        // x, y向上同时跳
        for ( int i = 20; i >= 0; --i ) {
            if ( lf[x][i] == lf[y][i]) continue;
            x = lf[x][i];
            y = lf[y][i];
        }
        return lf[x][0]; // 最近公共祖先
    }
    // 1.u表示当前结点, fa表示当前结点的父亲结点[ 自顶向下 ]
    static void dfs(int u, int fa) {
        lf[u][0] = fa; // u的2^0祖先节点就是父亲节点
        dept[u] = dept[fa] + 1; // 更新深度
        for ( int i = 1; (1<<i) <= dept[u]; ++i )
            lf[u][i] = lf[lf[u][i - 1]][i - 1]; // 2^i祖先节点就是2^(i-1)祖先节点的2^(i-1)祖先节点
        for ( int i = 0; i < g[u].size(); ++i ) {
            int v = g[u].get(i).to; // 下一个点
            if ( v != fa ) {
                int w = g[u].get(i).dis; // 边权
                pre[v] = pre[u] + w;
                dfs(v, u); // 递归求出子节点的深度和2^j祖先节点
            }
        }

    }
}
class Edge {
    public int to, dis;
    public Edge() {
    }
    public Edge(int to, int dis) {
        this.to = to;
        this.dis = dis;
    }
}

```

