# CHDATA - Rating 432

![Difficulty](https://img.shields.io/badge/Difficulty-Easy-green)

## Problem

### Cheaper Plan

Chef needs  **$G$**  GB of mobile data and can choose one of two plans:

- Plan A: pay a fixed amount of $F$ coins for any amount of data.
- Plan B: pay $C$ coins for each GB used.

Which plan is cheaper for Chef?

### Input Format

A single line containing three space-separated integers $F$, $C$ and $G$.

### Output Format

Print  **`A`**  if Plan A is cheaper,  **`B`**  if Plan B is cheaper, or  **`EQUAL`**  if both plans cost the same.

You may print each letter in either uppercase or lowercase (for example, `equal`, `Equal` and `EQUAL` are all accepted).

### Constraints
- $1 \le F \le 10000$
- $1 \le C \le 100$
- $1 \le G \le 100$
### Sample 1:
Input
Output

```
500 20 10
```

```
B
```

### Explanation:

Plan B costs $20 \cdot 10 = 200$ coins, which is less than $500$.

### Sample 2:
Input
Output

```
100 10 50
```

```
A
```

### Explanation:

Plan B costs $10 \cdot 50 = 500$ coins, which is more than $100$.

### Sample 3:
Input
Output

```
300 30 10
```

```
EQUAL
```

### Explanation:

Plan B costs $30 \cdot 10 = 300$ coins, the same as Plan A.

## Solution

**Language:** c_cpp  
**Runtime:** N/A  
**Memory:** N/A  
**Submitted:** 2026-12-12T01:52:08.214Z  

```c_cpp
#include <bits/stdc++.h>
using namespace std;

int main() {
	// your code goes here
	int f,c,g;
	cin>>f>>c>>g;
	if(f>c*g){
	    cout<<"B";
	}
	else if(f<c*g){
	    cout<<"A";
	}
	else{
	    cout<<"Equal";
	}
}

```

---

[View on CodeChef](https://www.codechef.com/problems/CHDATA)