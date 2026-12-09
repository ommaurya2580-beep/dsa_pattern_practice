# DSA Pattern Practice

A structured collection of Data Structures and Algorithms practice problems, organised by topic and problem-solving pattern.

## Suggested Topics

- Arrays and Strings
- Hashing: maps and sets
- Two Pointers
- Sliding Window
- Sorting and Binary Search
- Recursion and Backtracking
- Linked Lists
- Stacks and Queues
- Trees and Binary Search Trees
- Heaps
- Graphs
- Greedy Algorithms
- Dynamic Programming

## Recommended Format for Each Solution

```text
Problem:
Platform / Link:
Pattern:
Approach:
Time Complexity:
Space Complexity:
Edge Cases:
```

Add only problems that are actually present in the repository. Keep one clearly named source file per problem and avoid duplicate solutions with unclear filenames.

## Author

**Om Maurya** — [GitHub](https://github.com/ommaurya2580-beep)

<!-- cadence-audit:start -->
## Cadence Maintenance Notes
#include<bits/stdc++.h>
using namespace std;

void print(int n){
    int i,j;
    for (i=1;i<=n;i++)
    {
        for (j=1;j<=i;j++)
        {
            cout<<i;
        }
        cout<<"\n";
    }
    
}
int main(){
    int n;
    cout<<"enter number";
    cin>>n;
    print(n);
    return 0;

}

<!-- cadence-audit:end -->
