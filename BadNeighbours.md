`#include <iostream>`
`#include <cstring>`
`#include <list>`
`#include <vector>`
`#include <set>`
`#include <queue>`
`#include <string>`
`#include <algorithm>`
`#include <cstdio>`
`using namespace std;`
`typedef unsigned long long ll;`

`typedef vector<int> vi;`
`vi vec;`
`int n;`
`int dp[2][2][41];`

`// was zero selected, was previous selected, and current index`
`int solve(int zi, int pi, int i)`
`{`
	`if (dp[zi][pi][i] != -1)`
		`return dp[zi][pi][i];`

	`if (i == n-1)`
	`{`
		`return zi ? 0 : (pi == 0? vec.at(n-1) :0);`
	`}`

	`int res = 0;`

	`if (pi)`
	`{`
		`res = max(solve(zi, 0, i + 1), res);`
	`}`
	`else`
	`{`
		`res = max(res, vec.at(i) + solve(i==0 ? 1 : zi, 1, i + 1));`
		`res = max(res, solve(zi, 0, i + 1));`
	`}`

	`return dp[zi][pi][i] = res;`
`}`

`class BadNeighbors`
`{`
`public:`
	`int maxDonations(vi v)`
	`{`
		`vec.clear();`
		`vec.assign(v.begin(), v.end());`
		`n = v.size();`
		`for (int i = 0; i < 2; ++i)`
			`for (int j = 0; j < 2; ++j)`
				`for (int k = 0; k < n; ++k)`
					`dp[i][j][k] = -1;`
		`return solve(0, 0, 0);`
	`}`
`};`