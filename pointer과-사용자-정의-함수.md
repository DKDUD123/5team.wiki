# pointer
## 포인터를 이용한 값 변경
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
## 룰렛 게임
-사용자 정의 함수 4개(result_win, lose,bonus,retry)를 만든다. 당첨 또는 꽝이 나오면 룰렛 게임은 종료되고 보너스와 기회가 나오면 다시 돌릴수 있다. 
또한 y가 "돌린다". n은 돌리지 "않는다" 를 의미한다.
```c
#include <stdio.h>
#include <stdlib.h>
#include <time.h>


// 룰렛 결과 함수들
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