C언어의 주요 문법을 정리해 드리겠습니다. C언어는 절차적 프로그래밍 언어로, 다양한 제어문, 함수, 데이터 타입을 포함하고 있습니다. 아래는 C언어의 주요 문법 요소들입니다.

### 1. **기본 구조**
```c
#include <stdio.h>  // 라이브러리 포함

int main() {  // 메인 함수
    printf("Hello, World!\n");  // 출력문
    return 0;  // 프로그램 종료
}
```

### 2. **주요 데이터 타입**
- **정수형 (int)**: 정수값을 저장
- **실수형 (float, double)**: 실수값을 저장
- **문자형 (char)**: 문자 하나를 저장
- **불린형 (bool)**: 0 (false), 1 (true) 값을 가질 수 있음 (C99 이상)
- **void**: 반환값이 없는 함수에서 사용

```c
int a = 10;
float b = 3.14;
char c = 'A';
```

### 3. **변수 선언 및 초기화**
```c
int x = 5;   // 정수형 변수 선언 및 초기화
float y = 3.5;  // 실수형 변수 선언 및 초기화
char z = 'A';  // 문자형 변수 선언 및 초기화
```

### 4. **입력과 출력**
- **입력 (scanf)**
- **출력 (printf)**

```c
int num;
printf("Enter a number: ");
scanf("%d", &num);  // 정수형 입력

printf("You entered: %d\n", num);  // 출력
```

### 5. **제어문**
- **조건문 (if, else)**
```c
if (x > 0) {
    printf("Positive\n");
} else {
    printf("Non-positive\n");
}
```

- **switch문**
```c
switch (x) {
    case 1:
        printf("One\n");
        break;
    case 2:
        printf("Two\n");
        break;
    default:
        printf("Other\n");
}
```

- **반복문 (for, while, do-while)**
```c
for (int i = 0; i < 5; i++) {
    printf("%d\n", i);
}

while (x > 0) {
    printf("%d\n", x);
    x--;
}

do {
    printf("%d\n", x);
    x--;
} while (x > 0);
```

### 6. **함수**
- **함수 선언**
```c
int add(int a, int b);  // 함수 선언
```

- **함수 정의**
```c
int add(int a, int b) {
    return a + b;
}
```

- **함수 호출**
```c
int result = add(3, 4);  // 함수 호출
```

### 7. **포인터**
```c
int a = 10;
int *p = &a;  // 포인터 변수 선언 및 주소 저장
printf("%d\n", *p);  // 포인터를 통해 값에 접근
```

### 8. **배열**
```c
int arr[5] = {1, 2, 3, 4, 5};  // 배열 선언 및 초기화
printf("%d\n", arr[2]);  // 배열 값 접근
```

### 9. **구조체 (Struct)**
```c
struct Person {
    char name[50];
    int age;
};

struct Person p1;
p1.age = 25;
strcpy(p1.name, "John");
```

### 10. **메모리 관리**
- **동적 메모리 할당** (malloc, free)
```c
int *arr = (int *)malloc(sizeof(int) * 5);  // 동적 메모리 할당
if (arr == NULL) {
    printf("Memory allocation failed\n");
    return 1;
}
free(arr);  // 메모리 해제
```

### 11. **파일 입출력**
```c
FILE *fp;
fp = fopen("file.txt", "w");  // 파일 열기
fprintf(fp, "Hello, File!\n");  // 파일에 데이터 쓰기
fclose(fp);  // 파일 닫기
```

### 12. **주석**
```c
// 한 줄 주석

/*
  여러 줄 주석
  여러 줄에 걸쳐 설명을 작성할 때 사용
*/
```

이 외에도 C언어에는 여러 고급 기능이나 라이브러리가 있지만, 위의 내용은 기본적인 문법을 다루고 있습니다. C언어는 주로 시스템 프로그래밍, 임베디드 시스템 등에 많이 사용되며, 메모리 관리 및 성능 최적화에 중요한 역할을 합니다.