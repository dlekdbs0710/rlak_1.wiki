# 기말 내용 1주차(시험 범위) 
## 내용 정리본
### 코드 1
```c
#include <stdio.h>
int main()
{
  int n = 10; //정수형 변수n을 선언-> 값: 10으로 초기화 
  int n2 = n; //정수형 변수 n2를 선언-> n의 값을 복사, 저장(n2도 10을 가짐) 
  int* p = &n; //포인터 변수 p를 선언, n의 주소를 저장-> **p는 n이 저장되어 있는 메모리 위치를 가리킴**
- 
  int* p2 = p; //포인터 변수 p2를 선언, p의 값을 복사=> 결과 : p2도 n을 가리킴
}
```

cf)
- *n과 n2는 서로 다른 독립된 변수*

### 코드2
```c
#include <stdio.h>
int main()
{
  char arr[3] = { 10,20,30 };
  double darr[4] = { 10.1,20.2,30.3,40.4 };
  char* pc = &arr[0];
  double* pd = &darr[0];

}