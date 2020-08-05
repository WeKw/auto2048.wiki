## The way to submit a robot to auto2048

> ### Warning:
> 
> - You must submit a c++ file
> - Don't submit code can only play under than 3000 score.

### Example

- This is the example of AI

```cpp
#include "api.hpp"
int solve(int data[4][4]) { /* some code */ }
```

### Declartion

- The declaration of the main function you should write is:

```cpp
int solve(int data[4][4]);
```

- The array `data` is the numbers on 2048
- `(int)(1)` is refered to 2; `(int)(2)` is refered to 4; ...; `(int)(n)` is refered to (1 << n); ...
- The return type is: 0->up, 1->right, 2->down, 3->left.

### Function

- Auto2048 provides some functions for you to call(the functions in `api.hpp`):

```cpp
void solve(int x, int data[4][4], int &score);
int test(int x);
int test();
int step(int x, int data[4][4]);
```