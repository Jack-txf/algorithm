# algorithm-2

==续接上一版-v0521==

## 〇 文件读取

```c++
#include <iostream>
#include <fstream>
using namespace std;

typedef long long ll;
ll n, m, nums[1005];

int main()
{
    // 从这个里面读取1000个数字
	ifstream in;
    /*
    ifstream 读   ====（相对于对象来说） input，从某个位置读进来，相当于给对象输入
    ofstream 写   ====   从对象里面输出到某个位置
    fstream 可读可写
    */
	in.open("D:\\ChromeCoreDownloads\\numlist.txt", ios::in); 
	
	if ( !in.is_open()) {
		return 0;
	}
	
	int i = 1;
	for ( int j = 1; j <= 1000; ++j ) in >> nums[j];
	
	in.close();
	for ( int j = 1; j <= 1000; ++j ) {
		cout << nums[j] << endl;
	}
	return 0;
}
```

>- ios::in 只读
>- ios::out 只写
>- ios::app 从文件末尾开始写，防止丢失文件中原来就有的内容
>- ios::trunc 打开一个文件，然后清空内容
>- ios::ate 打开一个文件时，将位置移动到文件尾
>- ios::binary 二进制模式
>- ios::nocreate 打开一个文件时，如果文件不存在，不创建文件
>- ios::noreplace 打开一个文件时，如果文件不存在，创建该文件



**读取一行**

```c++
#include <iostream>
#include <vector>
#include <fstream>
#include <sstream>
#include <string>
using namespace std;

typedef pair<int,int> pii;
typedef long long ll;
const int N = 1e5+5, INFI = 0x3f3f3f3f;
ll n, m, nums[1005], ans = 0;

typedef struct {
	string name;
	int age;
	string sex;
	string desc;
}Peo;
vector<Peo> po;

int main()
{
	ifstream in;
	in.open("D:\\c_cpp\\text\\test.txt");
	if ( !in.is_open() ) return 0; //读取失败
	
	string str;
	while ( getline(in, str) ) {
		istringstream iss(str); // 放入istringstream中，用来类型转换
		Peo tmp; // 临时变量
		if ( !(iss >> tmp.name >> tmp.age >> tmp.sex >> tmp.desc) ) {
			cout << "解析失败\n";
			continue;
		}
		po.push_back(tmp);
	}
	
	for ( Peo p : po ) {
		cout << "Name: " << p.name << ", Age: " << p.age
                  << ", Sex: " << p.sex << ", Description: " << p.desc << endl;
	}
	
	in.close();
	return 0;
}
```



==**综合**==

需求：

文件内容读取

```txt
jack 2020-3-29 10:25:30 do
txf 2020-3-29 10:30:30 haha
hk 2020-4-29 10:06:30 op
ckl 2020-3-29 10:12:30 op
mary 2020-3-27 10:59:30 code
```

```c++
#include <iostream>
#include <fstream>
#include <sstream>
#include <vector>
#include <string>

using namespace std;

// 自定义的结构体
struct Log {
    string name;
    int y, m, d;
    int hou, min, sec;
    string thing;
};

// 函数用于解析日期时间字符串
bool parseDateTime(const string& ymdStr, const string& hmsStr,
	int& y, int& m, int& d, int& h, int& min, int& sec) {
    istringstream iss(ymdStr), iss2(hmsStr);
    char dash, colon, kong;
    if (!(iss >> y >> dash >> m >> dash >> d >> ws)) return false;
    if (!(iss2 >> h >> colon >> min >> colon >> sec)) return false;
    return true;
}

// 函数用于从文件中读取数据到vector<Log>
vector<Log> readLogsFromFile(const string& filename) {
    vector<Log> logs;
    ifstream file(filename);
    if (!file.is_open()) {
        cerr << "无法打开文件: " << filename << endl;
        return logs;
    }

    string line;
    while (getline(file, line)) {
        Log log;
        istringstream iss(line);
        if (!(iss >> log.name >> ws)) { // 读取name并忽略任何前置空白
            continue; // 如果name读取失败，则跳过该行
        }

        string ymdStr, hmsStr;
        if (!(iss >> ymdStr >> ws >> hmsStr >> log.thing)) { // 读取日期时间和thing
            continue; // 如果日期时间或thing读取失败，则跳过该行
        }

        // 解析日期时间
        if (!parseDateTime(ymdStr, hmsStr, log.y, log.m, log.d, log.hou, log.min, log.sec)) {
            continue; // 如果日期时间解析失败，则跳过该行
        }
        
        // 将解析的log添加到vector中
        logs.push_back(log);
    }

    file.close();
    return logs;
}

int main() {
    string filename = "D:\\c_cpp\\algorithm2\\file.txt"; // 假设你的文件名是logs.txt
    vector<Log> logs = readLogsFromFile(filename);

    // 输出读取到的logs
    for (const auto& log : logs) {
        cout << log.name << " "
             << log.y << "-" << log.m << "-" << log.d << " "
             << log.hou << ":" << log.min << ":" << log.sec << " "
             << log.thing << endl;
    }

    return 0;
}
```

`std::ws`用于跳过输入流中的前导空白字符（包括空格、制表符、换行符等）。当你从输入流中读取数据时，这非常有用，特别是当你想要跳过字符串开始处的任何空白字符时。



## ①数学定理

### 1.二项式定理

**==公式：==** 
$$
(a + b)^k = \sum_{i=1}^n C_{n}^{i} * a^i * b^j，其中i+j=n
$$
<img src=".\res\erxiangshi.png" style="zoom: 67%;" />

题目链接：https://www.acwing.com/problem/content/213/

```c++
#include <iostream>
#include <vector>
#include <algorithm>
#include <cstring>
#include <string>
using namespace std;

typedef pair<int,int> pii;
typedef long long ll;
const int N = 1e5+5, MOD = 10007;
int n, m, a, b, k;

ll qmi( ll x, ll y ) {
	ll res = 1;
	while ( y ) {
		if ( y & 1 ) res = res * x % MOD;
		x = x * x % MOD;
		y >>= 1;
	}
	return res;
}

int main()
{
	cin >> a >> b >> k >> n >> m;
	ll resa = qmi(a, n), resb = qmi(b, m);
	ll rest = 1;
	for ( int i = 1, j = k - n + 1; i <= n; ++i, ++j ) {
		rest = rest * j * qmi(i, MOD - 2) % MOD; // 逆元
	}

	cout << resa * resb * rest % MOD << endl;

	return 0;
}
```





## ②区间dp

### 1.石子合并

题目链接：https://www.luogu.com.cn/problem/P1775

<img src=".\res\shizihebing.png" style="zoom:67%;" />

```c++
#include <iostream>
#include <vector>
#include <algorithm>
#include <cstring>
#include <string>
using namespace std;

typedef pair<int,int> pii;
typedef long long ll;
const int N = 3e2+5, INFI = 0x3f3f3f3f;
int n, m, dp[N][N], pre[N], s[N];

int main()
{
	cin >> n;
	
	for ( int i = 1; i <= n; ++i ) {
		cin >> s[i];
		pre[i] = pre[i-1] + s[i];
	}
	memset(dp, 0x3f, sizeof(dp));

	for ( int len = 1; len <= n; ++len ) {
		for ( int l = 1; l + len - 1 <= n; ++l ) {
			int r = l + len - 1;
			if ( len == 1 ) {
				dp[l][r] = 0;
			}
			else {
				for ( int k = l; k < r; ++k ) {
					dp[l][r] = min(dp[l][r], dp[l][k] + dp[k+1][r] + pre[r] - pre[l-1]);
				}
			}
		}
	}
	cout << dp[1][n] << endl;
	return 0;
}
```



### 2.加强版石子合并

题目链接：https://www.luogu.com.cn/problem/P5569

<img src=".\res\shizi2.png" style="zoom:67%;" />

```c++
```





## ③背包问题

### 1.货币系统

<img src=".\res\bb01.png" style="zoom:67%;" />

```c++
#include <iostream>
using namespace std;

typedef long long ll;
ll v, n, cron[30], dp[30][10005];

int main()
{
	cin >> v >> n;
	for ( int i = 1; i <= v; ++i ) {
		cin >> cron[i];
	}
	// 初始化
	for ( int i = 0; i <= v; ++i ) {
		dp[i][0] = 1;
	}
	for ( int i = 1; i <= v; ++i ) {
		for ( int j = 1; j <= n; ++j ) {
			for ( int k = 0; k * cron[i] <= j; ++k ) {
				dp[i][j] += dp[i-1][j - k*cron[i]];
			}
		}
	}
	
	cout << dp[v][n] << endl;
	return 0;
}
```



### 2.01背包

题目略过！！！

```c++
#include <iostream>
using namespace std;

int n, v, V[1005], W[1005];
int dp[1005][1005];

int main()
{
	cin >> n >> v;
	for ( int i = 1; i <= n; ++i ) {
		cin >> V[i] >> W[i];
	}

	for ( int i = 0; i <= n; ++i )
		dp[i][0] = 0;

	for ( int i = 1; i <= n; ++i ) {
		for ( int j = 1; j <= v; ++j ) {
			if ( j < V[i] ) {
				dp[i][j] = dp[i-1][j];
			}
			else {
				dp[i][j] = max(dp[i-1][j], dp[i-1][j-V[i]] + W[i]);
			}
		}
	}
	cout << dp[n][v] << endl;
	return 0;
}
// 优化版本
#include <iostream>
using namespace std;

int n, v, V[1005], W[1005];
int dp[1005];
int main()
{
	cin >> n >> v;
	for ( int i = 1; i <= n; ++i ) {
		cin >> V[i] >> W[i];
	}
	for ( int i = 1; i <= n; ++i ) {
		for ( int j = v; j >= V[i]; --j ) {
			dp[j] = max(dp[j], dp[j-V[i]] + W[i]);
		}
	}
	cout << dp[v] << endl;
	return 0;
}
```



### 3.完全背包

题目略！！！

```c++
// 未优化版本
#include <iostream>
using namespace std;

const int MN = 1e3+5, INFI = 0x3f3f3f3f;
int N, V, v[MN], w[MN], dp[MN][MN];

int main()
{
	cin >> N >> V;
	dp[0][0] = 0;
	
	for ( int i = 1; i <= N; ++i ) cin >> v[i] >> w[i];
	
	for ( int i = 1; i <= N; ++i ) {
		for ( int j = 1; j <= V; ++j ) {
			dp[i][j] = dp[i-1][j];
			for ( int k = 0; k * v[i] <= j; ++k ) {
				dp[i][j] = max(dp[i][j], dp[i-1][j- k*v[i]] + k * w[i]);
			}
		}
	}
	cout << dp[N][V] << endl;
	return 0;
}
// 优化版本
#include <iostream>
using namespace std;

const int MN = 1e3+5, INFI = 0x3f3f3f3f;
int N, V, v[MN], w[MN], dp[MN];

int main()
{
	cin >> N >> V;
	dp[0] = 0;
	
	for ( int i = 1; i <= N; ++i ) cin >> v[i] >> w[i];
	
	for ( int i = 1; i <= N; ++i ) {
		for ( int j = 1; j <= V; ++j ) {
			if ( j - v[i] >= 0 )
				dp[j] = max(dp[j], dp[j- v[i]] + w[i]);
		}
	}
	cout << dp[V] << endl;
	return 0;
}
```



### 4.包子凑数

<img src=".\res\baozi.png" style="zoom: 50%;" />

```c++
#include <iostream>
using namespace std;

typedef long long ll;
const int N = 1e2+5, V = 1e4+5, INFI = 0x3f3f3f3f;
int n, bao[N];
bool no[V], dp[N][V];
// dp[i][j]表示前i笼包子能否凑出整数j  (完全背包)
int main()
{
	cin >> n;
	for ( int i = 1; i <= n; ++i ) {
		cin >> bao[i];
		if ( bao[i] == 1 ) { // 投机取巧了
			cout << 0 << endl;
			return 0;
		}
	}
	
	for (int i = 0; i <= n; ++i ) dp[i][0] = true;
	for ( int i = 1; i <= n; ++i ) {
		for ( int j = 1; j <= V; ++j ) {
			dp[i][j] = dp[i-1][j];
			for ( int k = 0; k * bao[i] <= j; ++k ) {
				dp[i][j] |= dp[i-1][j - k*bao[i]];
			}
		}
	}
	
	for (int i = 1; i <= n; ++i ) {
		for ( int j = 1; j <= V; ++j ) {
			if ( dp[i][j] == false ) no[j] = true;
			else no[j] = false;
		}
	}
	int total = 0;
	for ( int j = 1; j <= V; ++j ) if ( no[j]) total++;
	if ( total >= 5000) cout << "INF\n"; // 不知道，反正就是凭感觉写的5000
	else cout << total << endl;

	return 0;
}

// 正解------------------------------------

```



### 5.砝码称重

<img src=".\res\fama.png" style="zoom: 50%;" />

```c++
#include <iostream>
#include <algorithm>
using namespace std;

typedef long long ll;
const int N = 2e5+5, INFI = 0x3f3f3f3f;
int n, m, w[105];
bool dp[105][N], can[N];
// 和包子凑数很类似，dp[i][j]表示前i中物品，能否凑齐数字j
int main()
{
	cin >> n;
	int total=  0;
	for ( int i = 1; i <= n; ++i ) {
		cin >> w[i];
		dp[i][0] = true;
		total += w[i];
	}
	dp[0][0] = true;
	
	for ( int i = 1; i <= n; ++i ) {
		for ( int j = 1; j <= total; ++j ) {
			dp[i][j] = dp[i-1][j] | dp[i-1][j+w[i]] | dp[i-1][abs(j - w[i])];
		}
	}
	int ans = 0;
	for ( int j = 1; j <= total; ++j ) {
		for ( int i = 1; i <= n; ++i ) {
			if ( dp[i][j] ) {
				ans++;
				break;
			}
		}
	}

	cout << ans << endl;
	return 0;
}
```



### 6.倍数问题

较为 特殊

<img src=".\res\bs.png" style="zoom:60%;" />

```c++
// 枚举优化
#include <bits/stdc++.h>
using namespace std;

const int N = 1e3+5;
int n, k;
vector<int> yu[N];

int main()
{
	cin >> n >> k;
	int t;
	for ( int i = 1; i <= n; ++i ) {
		cin >> t;
		yu[t % k].push_back(t);
	}
	
	for ( int i = 0; i < k; ++i ) {
		sort(yu[i].begin(), yu[i].end());
	}
	/*
	(a%k + b%k + c%k)%k == 0;
	(i   +  j  +  p )%k == 0  ====> p = ( 0 - (i+j)%k + k ) % k;
	*/
	int p, a, b, c, ans = -1;
	for ( int i = 0; i < k; ++i ) {
		for ( int j = 0; j < k; ++j ) {
			int p = ( 0 - (i+j)%k + k ) % k;
			if ( yu[i].size() && yu[j].size() && yu[p].size() ) {
				a = *(yu[i].end() - 1);
				if ( i != j && j != p && i!= p ) {
					b = *(yu[j].end() - 1);
					c = *(yu[p].end() - 1);
				}else if ( i == j && j == p ) {
					if ( yu[i].size() < 3 ) continue;
					b = *(yu[i].end() - 2);
					c = *(yu[i].end() - 3);
				}
				else if ( i == j && j != p ) {
					if ( yu[i].size() < 2 ) continue;
					b = *(yu[i].end() - 2);
					c = *(yu[p].end() - 1);
				} else if ( i == p && j != p ) {
					if ( yu[i].size() < 2 ) continue;
					b = *(yu[j].end() - 1);
					c = *(yu[i].end() - 2);
				} else if ( i != j && j == p ){
					if ( yu[j].size() < 2 ) continue;
					b = *(yu[j].end() - 1);
					c = *(yu[j].end() - 2);
				}
				int u = a + b + c;
				if ( u >= ans ) {
					ans = u;
				}
//				ans = max(ans, u);
			}
		}
	}
	cout << ans << '\n';
	return 0;
}
```

