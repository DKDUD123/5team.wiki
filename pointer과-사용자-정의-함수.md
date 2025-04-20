# pointer
## 1. 포인터를 이용한 값 변경
```c
#include <stdio.h>
void changeValue(int* p)
{
	*p = 100; // 포인터를 통해 값 변경
}
// main 함수에서 changeValue 호출
int main()
{
	int a = 10;
	printf("Before change: %d\n", a); //10 출력
	changeValue(&a); // 포인터를 통해 값 변경
	printf("After change: %d\n", a); //10-> 100으로 출력됨.
	return 0;
}
```
## 2. 룰렛 게임
-사용자 정의 함수 4개(result_win, lose,bonus,retry)를 만든다. 당첨 또는 꽝이 나오면 룰렛 게임은 종료되고 보너스와 기회가 나오면 다시 돌릴수 있다. 
또한 y가 "돌린다". n은 돌리지 "않는다" 를 의미한다.
```c
#include <stdio.h>
#include <stdlib.h>
#include <time.h>


// 2,룰렛 결과 함수들
void result_win() {
    printf(" 당첨입니다!\n");
    exit(0);
}

void result_lose() {
    printf(" 꽝입니다.\n");
    exit(0);
}

void result_bonus() {
    printf(" 보너스 타임! 추가 기회 드립니다!\n");
}

void result_retry() {
    printf(" 한번더!\n");
}

// 함수 포인터 타입 정의
typedef void (*RouletteResult)();

int main() {
    // 랜덤 시드 설정
    srand((unsigned int)time(NULL));

    // 함수 포인터 배열
    RouletteResult results[] = {
        result_win, result_lose, result_bonus, result_retry
    };

    const int NUM_RESULTS = sizeof(results) / sizeof(results[0]);
    char choice;

    printf("룰렛 게임에 오신 걸 환영합니다!\n");

    while (1) {
        printf("\n룰렛을 돌리시겠습니까? (y/n): ");
        scanf_s
        (" %c", &choice);

        if (choice == 'n' || choice == 'N') {
            printf("게임을 종료합니다. 안녕히 가세요!\n");
            break;
        }
        else if (choice == 'y' || choice == 'Y') {
            int index = rand() % NUM_RESULTS;
            results[index]();  // 랜덤한 함수 실행!
        }
        else {
            printf("잘못된 입력입니다. 다시 시도하세요.\n");
        }
    }

    return 0;
}
```
## 3. 이차함수 해 구하기
- x1, x2를 함수에 포인터로 전달하여 함수 안에서 수정이 가능하다.
- 판별식 결과에 따라 -1, 0, 1을 반환해서 상태를 구분한다.
- 루트 계산을 위한 sqrt() 사용 했다.
```c
#include <math.h>  
#include <stdio.h>  

// 이차방정식의 해를 구하는 함수  
int quadraticEqn(int a, int b, int c, double* x1, double* x2) 
{
    double d = b * b - 4 * a * c; // 판별식 계산  

    if (d < 0) {
        return -1; // 실근 없음  
    }
    else if (d == 0) {
        *x1 = -b / (2.0 * a);
        return 0; // 중근  
    }
    else {
        *x1 = (-b + sqrt(d)) / (2.0 * a);
        *x2 = (-b - sqrt(d)) / (2.0 * a);
        return 1; // 서로 다른 두 실근  
    }
}

int main() {
    int a , b , c;
	scanf_s("%d %d %d", &a, &b, &c); // a, b, c 입력 받기
    double x1 = 0, x2 = 0;

    int result = quadraticEqn(a, b, c, &x1, &x2);

    if (result == -1) {
        printf("실근이 없습니다.\n");
    }
    else if (result == 0) {
        printf("중근: x = %.2f\n", x1);
    }
    else {
        printf("서로 다른 두 실근: x1 = %.2f, x2 = %.2f\n", x1, x2);
    }

    return 0;
}
```

## 4. 덧셈, 뺄셈 함수
```c
#inciude <stdio.h>

int add(int a, int b) {
	return a + b;
}

int subtract(int a, int b) {
	return a - b;
}

int operate(int x, int y, int (*func) (int, int)) {
	return func(x, y);
}

int main() {
	int num1 = 21, num 2 = 11;

	int result1 = operate(num1, num2, add);
	printf(“덧셈 결과: %d\n”, result1); 

	int result2 = operate(num1, num2, subtract);
	printf(“뺄셈 결과: %d\n”, result2); 

	return 0;
}
```	


## 5. 기분을 물어보는 함수 
```c

#include <stdio.h>

void sayHello() {
	printf(“안녕 오늘 기분은 어때? 😄\n”);

void saySad() {
	printf(“왜 피곤할까요? ‘시험기간’ 이라서요ㅠㅠ 😂\n”);

void sayCheer() {
	printf(“힘내요! 🍀\n”);
}

int main() {
	void (*actions[3] ) () = { sayHello, saySad, sayCheer };

	int choice;
	printf(“원하는 행동을 고르세요 (1: 인사, 2: 농담, 3: 응원): “);
	scanf(“%d”, &choice);

	if (choice >= 1 && choice <=3 {
		actions [choice - 1]();
}	else {
		printf(“잘못된 선택이에요! 😅\n”);
}
	return 0;
}
```

## 6. 사용자 정의 함수: 온도에 따라 날씨 상태 출력
- 30도이상=매우더움,20도이상=따뜻함,10도이상=신선함,0도이상=추움
```
#include <iostream>
using namespace std;

void describeWeather(int temperature) {
    if (temperature >= 30) {
        cout << "날씨: 매우 더움 🔥" << endl;
    } else if (temperature >= 20) {
        cout << "날씨: 따뜻함 ☀️" << endl;
    } else if (temperature >= 10) {
        cout << "날씨: 선선함 🍃" << endl;
    } else if (temperature >= 0) {
        cout << "날씨: 추움 🥶" << endl;
    } else {
        cout << "날씨: 매우 추움 ❄️" << endl;
    }
}

int main() {
    int temp;
    cout << "현재 온도를 입력하세요 (섭씨): ";
    cin >> temp;

    describeWeather(temp); // 사용자 정의 함수 호출

    return 0;
}
```

## 7.  사용자 정의 함수: 미세먼지 농도에 따라 상태 출력
- 미세먼지농도30이하=좋음,미세먼지농도80이하=보통,미세먼지농도150이하=나쁨,미세먼지농도그외=매우나쁨
```
#include <iostream>
using namespace std;

void checkDustLevel(int pm10) {
    cout << "미세먼지 농도: " << pm10 << "㎍/m³" << endl;

    if (pm10 <= 30) {
        cout << "상태: 좋음 😊" << endl;
    } else if (pm10 <= 80) {
        cout << "상태: 보통 😐" << endl;
    } else if (pm10 <= 150) {
        cout << "상태: 나쁨 😷" << endl;
    } else {
        cout << "상태: 매우 나쁨 🚫" << endl;
    }
}

int main() {
    int dust;
    cout << "오늘의 미세먼지(PM10) 농도를 입력하세요 (㎍/m³): ";
    cin >> dust;

    checkDustLevel(dust); // 사용자 정의 함수 호출
```

## 8. 리스트에서 짝수만 출력
```
#include <stdio.h>

void print_even_numbers(int numbers[], int size) {
    for (int i = 0; i < size; i++) {
        if (numbers[i] % 2 == 0) {
            printf("%d\n", numbers[i]);
        }
    }
}

int main() {
    int numbers[] = {1, 2, 3, 4, 5, 6};
    int size = sizeof(numbers) / sizeof(numbers[0]);

    print_even_numbers(numbers, size);

    return 0;
}
```

## 9. 시급 계산기
```
#include <stdio.h>

int calculate_pay(int hours, int hourly_wage) {
    return hours * hourly_wage;
}

int main() {
    int hours = 8;
    int wage = 12000;
    int total = calculate_pay(hours, wage);
    printf("총 급여: %d원\n", total);
    return 0;
}
```

## 10. 택시요금 계산
```
#include <stdio.h>

int calculate_taxi_fare(float distance_km) {
    int base_fare = 3800;
    float extra_distance = distance_km - 2.0; // 2km까지는 기본요금
    int extra_fare = 0;

    if (extra_distance > 0) {
        extra_fare = (int)(extra_distance * 1000) / 132 * 100; // 132m당 100원
    }

    return base_fare + extra_fare;
}

int main() {
    float distance = 5.3;
    int fare = calculate_taxi_fare(distance);
    printf("택시 요금은 %d원입니다.\n", fare);
    return 0;
}
```