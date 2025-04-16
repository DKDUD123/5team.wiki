# pointer
## 포인터를 이용한 값 변경
```c
* #include <stdio.h>
void changeValue(int* p)
{
	*p = 100; // 포인터를 통해 값 변경
}
// main 함수에서 changeValue 호출
int main()
{
	int a = 10;
	printf("Before change: %d\n", a);
	changeValue(&a); // 포인터를 통해 값 변경
	printf("After change: %d\n", a);
	return 0;
}