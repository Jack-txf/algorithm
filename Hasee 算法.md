# Hasee 算法

# 1.树上差分前缀和

## 1.求和

<center>
    <img src="D:\my_note\algorithm-git\imgs\qiuhe01.png" style="zoom:40%;" />
    <img src="D:\my_note\algorithm-git\imgs\qiuhe02.png" style="zoom:40%;" />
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

<img src="D:\my_note\algorithm-git\imgs\dianjuli.png" style="zoom:55%;" />

```c++
```

