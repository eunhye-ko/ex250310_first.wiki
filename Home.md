Welcome to the ex250310_first wiki!

[네이버-](hpps;//www.naver.com)
* [[C언어 주요 문법 정리]]

***
## 1.연습 제목 1

- 메롱 1
- 메롱2

## 2.연습 제목 2

* 태그 1
* 태그 2

```c
#include <stdio.h> //printf() 
#include <stdlib.h> //malloc(), free() 메모리를 자유롭게 생성 아니면 삭제하는 것 
int main()
{
	int* p = malloc(sizeof(int)*4); //16B

	p[0] = 10;
	p[1] = 20;
	p[2] = 30;
	p[3] = 40;

	printf("data : %d\n", p[0]);
	printf("data : %d\n", p[1]);
	printf("data : %d\n", p[2]);
	printf("data : %d\n", p[3]);

	free(p); //heap 메모리를 삭제
}

//#include <stdio.h> //printf() 
//#include <stdlib.h> //malloc(), free() 메모리를 자유롭게 생성 아니면 삭제하는 것 
//int main()
//{
//	int* p = malloc(sizeof(int)); //상수값 함부로 쓰지 않음
//
//	*p = 10;
//	printf("data : %d\n", *p);
//
//	free(p); //heap 메모리를 삭제
//}

//#include <stdio.h> //printf() 
//#include <stdlib.h> //malloc(), free() 메모리를 자유롭게 생성 아니면 삭제하는 것 
//int main()
//{
//	double* p = malloc(sizeof(double)); //상수값 함부로 쓰지 않음
//
//	*p = 100.67;
//	printf("data : %g\n", *p);
//
//	free(p);
//}

//#include <stdio.h> //printf() 
//#include <stdlib.h> //malloc(), free() 메모리를 자유롭게 생성 아니면 삭제하는 것 
//int main()
//{
//	double* p = malloc(8);
//
//	*p = 100.67;
//	printf("data : %g\n", *p);
//
//	free(p);
//}

//#include <stdio.h> //printf() 중요 시험 문제임
//#include <stdlib.h> //malloc(), free() 메모리를 자유롭게 생성 아니면 삭제하는 것 
//int main()
//{
//	int* p = malloc(4);
//
//	*p = 100;
//	printf("data : %d\n", *p);
//
//	free(p);
//}

//#include <stdio.h>
//void PrintInteger(int data) //지역변수만 사용
//{
//	printf("data : %d\n", data);
//}
//int main()
//{
//	PrintInteger(10);
//	int n = 20;
//	PrintInteger(n);
//}

//#include <stdio.h>
//int g = 200; //전역 변수
//int* pg = &g;
//
//void PrintClobalData();
//{
//	printf("gd : %d %d\n", g, *pg);
//	//printf(" %d %d\n", n, *pg); 지역 변수는 함수내에서만 사용 가능, 전역변수는 별로 안씀 
//}
//int main()
//{
//	//메모리/ 변수, 상수----시험
//	int n = 10;
//	int* p = &n;
//
//	printf(" %d %d\n", n, *p);
//	printf(" %d %d\n", n, *pg);
//}

//#include <stdio.h>
//int g = 200; //전역 변수
//int* pg = &g;
//
//int main()
//{
//	//메모리/ 변수, 상수----시험
//	int n = 10;
//	int* p = &n;
//
//	printf(" %d %d\n", n, *p);
//}

//#include <stdio.h>
//int main()
//{
//	//char s[4] = "ABC";
//	//char s[4] = { 'A', 'B', 'C','\0' };
//	//char s[4] = { 'A', 'B', 'C' }; //3이라고 하면 안됨-> 문자열(연속한 집합)이 될려면 항상 끝에 널이 필요.
//	//char s[] = { 'A', 'B', 'C' }; //3이 생략됨
//	char s[] = "ABC"; //4가 생략 (위에 다 외워)
//
//	printf("string : %s\n", s);
//	printf("string : %s\n", &s[0]);
//	// ' A' ' B' 'c '
//
//
//	printf("%c\n", s[0]);
//	printf("%c\n", s[1]);
//	printf("%c\n", s[2]);
//}

//#include <stdio.h>
//int main()
//{
//	//char s[4] = "ABC";
//	//char s[4] = { 'A', 'B', 'C','\0' };
//	char s[4] = { 'A', 'B', 'C' };
//
//	printf("string : %s\n", s);
//	printf("string : %s\n", &s[0]);
//	// ' A' ' B' 'c '
//
//
//	printf("%c\n", s[0]);
//	printf("%c\n", s[1]);
//	printf("%c\n", s[2]);
//}

//#include <stdio.h>
//int main()
//{
//	char s[4] = "ABC";
//
//	printf("string : %s\n", s);
//	printf("string : %s\n", &s[0]);
//	// ' A' ' B' 'c '
//
//
//	printf("%c\n", s[0]);
//	printf("%c\n", s[1]);
//	printf("%c\n", s[2]);
//}

//#include <stdio.h>
//int main()
//{
//	char s[4] = "ABC";
//
//	printf("string : %s\n", s);
//	// ' A' ' B' 'c '
//
//
//	printf("%c\n", s[0]);
//	printf("%c\n", s[1]);
//	printf("%c\n", s[2]);
//}

//#include <stdio.h>
//int main()
//{
//	const char* s = "ABC";
//
//	printf("string : %s\n", s);
//	// ' A' ' B' 'c '
//	
//
//	printf("%c, %c, %c\n", s[0], s[1], s[2]);
//}

```