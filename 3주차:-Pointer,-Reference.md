![image](https://github.com/user-attachments/assets/72a1aade-d138-44d2-b38b-a9971cf7e6ce)
```cpp
#include <iostream>
using namespace std;
int main() {
	int n = 10;
	int* p1 = &n;
	int* p2 = p1;

	cout << *p1 << "," << *p2 << endl;
}
```