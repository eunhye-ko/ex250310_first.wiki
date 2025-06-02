```c
#include <stdio.h>
struct Person //c++
{
	//char name[20]; //0
	char* name;//0 => 리터널 문자열을 저장 X
	int age;
};
int main()
{
	struct Person p1 = { "홍길동", 30 }; //홍길동 실행 중 변경 불가 할려면 힙 메모리를 넣고 그 힙메모리를 가리켜서 변경

	printf("name : %s, sge: %d\n", p1.name, p1.age); //오늘은 최근꺼랑 지금꺼만 일단 기억
}

//#include <stdio.h>
//struct Person
//{
//	char name[20];
//	int age;
//};
//int main()
//{
//	Person p1 = { "홍길동", 30 };
//
//	printf("name : %s, sge: %d\n", p1.name, p1.age); //오늘은 최근꺼랑 지금꺼만 일단 기억
//}
```

```c
#pragma warning(disable:4996) //오류 번호 허용
#include <stdio.h>
#include <string.h>
#include <stdlib.h>

int main()
{
	char* sarr[1000] = { 0 };
	int countStr = 0;

	while (1)
	{
		char buf[100];

		printf("문자열 입력 : ");
		gets_s(buf, 100); //임시 저장을 해줌 ,,입력받아

		// if (buf == "exit") 주소 비교
		if (strcmp(buf, "exit") == 0) //문자열 비교
			break;
		else
		{
			printf("string : %s\n", buf);
			char* s = (char*)malloc(strlen(buf) + 1);
			strcpy(s, buf);

			sarr[countStr++] = s;
		}
	}

	for (int i = 0; i < countStr; ++i)
		printf("[%d] : %s\n", i, sarr[i]);

	for (int i = 0; i < countStr; ++i)
		free(sarr[i]);

}

//#pragma warning(disable:4996) //오류 번호 허용
//#include <stdio.h>
//#include <string.h>
//#include <stdlib.h>
//
//int main()
//{
//	char* sarr[1000] = { 0 };
//	int countStr = 0;
//
//	while (1)
//	{
//		char buf[100];
//
//		printf("문자열 입력 : ");
//		gets_s(buf, 100); //임시 저장을 해줌 ,,입력받아
//
//		// if (buf == "exit") 주소 비교
//		if (strcmp(buf, "exit") == 0) //문자열 비교
//			break;
//		else
//		{
//			printf("string : %s\n", buf);
//			char* s = (char*)malloc(strlen(buf) + 1);
//			strcpy(s, buf);
//
//			sarr[countStr++] = s;
//		}
//	}
//
//	for (int i = 0; i < countStr; ++i)
//		printf("[%d] : %s\n", i, sarr[i]);
//}

//#pragma warning(disable:4996) //오류 번호 허용
//#include <stdio.h>
//#include <string.h>
//
//int main()
//{
//	char* sarr[1000] = { 0 };
//	int countStr = 0;
//
//	while (1)
//	{
//		char buf[100];
//
//		printf("문자열 입력 : ");
//		gets_s(buf, 100); //임시 저장을 해줌 ,,입력받아
//
//		// if (buf == "exit") 주소 비교
//		if (strcmp(buf, "exit") == 0) //문자열 비교
//			break;
//		else
//		{
//			printf("string : %s\n", buf);
//			sarr[countStr++] = buf;
//		}
//	}
//	
//	for (int i = 0; i < countStr; ++i)
//		printf("[%d] : %s\n", i, sarr[i]);
//}

```
```c
#pragma warning(disable:4996) //오류 번호 허용
#include <stdio.h>
#include <string.h>

int main()
{
	while (1)
	{
		char buf[100];

		printf("문자열 입력 : ");
		gets_s(buf, 100); //임시 저장을 해줌 ,,입력받아

		// if (buf == "exit") 주소 비교
		if (strcmp(buf, "exit")==0) //문자열 비교
			break;
		printf("string : %s\n", buf);
	}
}

//#pragma warning(disable:4996) //오류 번호 허용
//#include <stdio.h>
//#include <string.h>
//
//int main()
//{
//	while (1)
//	{
//		char buf[100];
//
//		printf("문자열 입력 : ");
//		gets_s(buf, 100); //임시 저장을 해줌 ,,입력받아
//
//		// if (buf == "exit") 주소 비교
//		if (buf[0] == "exit"[0] &&
//			buf[1] == "exit"[1] &&
//			buf[2] == "exit"[2] &&
//			buf[3] == "exit"[3] &&
//			buf[4] == "exit"[4] &&
//			)
//			break;
//		printf("string : %s\n", buf); 
//	}
//}

//#pragma warning(disable:4996) //오류 번호 허용
//#include <stdio.h>
//#include <string.h>
//
//int main()
//{
//	const char* s1 = "ABC";
//	const char* s2 = "abc";
//
//	printf(" %d\n", strcmp(s1, s2)); //비교할때 각 문자 코드 값을 비교
//	printf(" %d\n", strcmp(s2, s1)); //비교할때 각 문자 코드 값을 비교
//	printf(" %d\n", strcmp("12345", "12345")); //비교할때 각 문자 코드 값을 비교
//}

//#pragma warning(disable:4996) //오류 번호 허용
//#include <stdio.h>
//#include <string.h>
//
//int main()
//{
//	const char* s1 = "ABC";
//	const char* s2 = "abc";
//
//	printf(" %d\n", strcmp(s1, s2)); //비교할때 각 문자 코드 값을 비교
//	printf(" %d\n", strcmp(s2, s1)); //비교할때 각 문자 코드 값을 비교
//	printf(" %d\n", strcmp("12345", "12345")); //비교할때 각 문자 코드 값을 비교
//}
```
```c
//#pragma warning(disable:4996) //오류 번호 허용
//#include <stdio.h>
//#include <string.h>
//
//int main()
//{
//	//strcpy(복사), stract(덧붙이기), strcmp(비교), strlen(길이)
//	char buf[100] = "ABC";
//	const char* s = "Hello!";
//
//	printf("len : %d \n", strlen(buf));
//	printf("len : %d \n", strlen(s));
//}

//#pragma warning(disable:4996) //오류 번호 허용
//#include <stdio.h>
//#include <string.h>
//
//int main()
//{
//	//strcpy(복사), stract(덧붙이기), strcmp(비교), strlen(길이)
//	char buf[100]="ABC";
//	const char* s = "Hello!";
//
//	strcat(buf, s);
//	buf[0] = 'H';
//	printf("%s %s \n", buf, s);
//}

////#pragma warning(disable:4996)
//#include <stdio.h>
//#include <string.h>
//
//int main()
//{
//	//strcpy(복사), stract(덧붙이기), strcmp(비교), strlen(길이)
//	char buf[100];
//	const char* s = "Hello!";
//
//	strcpy_s(buf,100, s);
//	buf[0] = 'H';
//	printf("%s %s \n", buf, s);
//}

//#pragma warning(disable:4996)
//#include <stdio.h>
//#include <string.h>
//
//int main()
//{
//	//strcpy(복사), stract(덧붙이기), strcmp(비교), strlen(길이)
//	char buf[100];
//	const char* s = "Hello!";
//
//	strcpy(buf+1, s);
//	buf[0] = 'H';
//	printf("%s %s \n", buf, s);
//}

//#pragma warning(disable:4996)
//#include <stdio.h>
//#include <string.h>
//
//int main()
//{
//	//strcpy(복사), stract(덧붙이기), strcmp(비교), strlen(길이)
//	char buf[100];
//	const char* s = "Hello!";
//
//	strcpy(buf, s);
//	//strcpy(&buf[0], s);
//	printf("%s %s \n", buf, s);
//}

```
```c
//#include <stdio.h>
//
//int main()
//{
//	char buf[100];
//
//	printf("문자열 입력: ");
//	gets_s(buf, 100);
//
//	printf("string  : %s\n", buf);
//}

//#include <stdio.h>
//
//int main()
//{
//	char buf[10] = "ABC"; //변경가능
//
//	char* s1 = buf;
//	const char* s2 = buf;
//
//	s1[1] = 'Z';
//	//s2[1] = 'Z';
//	printf("%s %s %s\n", s1, s2, buf);
//}

//#include <stdio.h>
//
//int main()
//{
//	char* s1 = "ABC";
//	const char* s2 = "ABC"; //변경불가 (싱수)
//
//}
```
```c
//#include <stdio.h>
//
//int main()
//{
//	char* s1 = NULL;
//	const char* s2 = NULL;
//
//	char c = 'A';
//	s1 = &c;
//	s2 = &c;
//
//	*s1 = 'Z';
//	*s2 = 'Z';
//	printf("%c %c %c\n", *s1, *s2, c);
//}

//#include <stdio.h>
//
//int main()
//{
//	char s1[100] = "ABCD";
//	const char* s2 = "ABCD"; //문자를 사용할때 콘스트 필요
//	printf("string: %s\n", s1);
//	printf("string: %s\n", s2);
//}
```
```c
//#include <stdio.h>
//struct Point
//{
//	int x;
//	int y;
//};
//
//void PrintPoint(Point* p)
//
//{
//	printf("(%d, %d)\n", p->x, p->y);
//}
//void SetPoint(Point* p, int x, int y) 
//{
//	p->x = p->y = 0;
//}
//void ResetPoint(Point* p)
//
//{
//	p->x = 0;
//	p->y = 0;
//}
//int main()
//
//{
//	Point pt1 = { 1,2 };
//
//	PrintPoint(&pt1);
//	SetPoint(&pt1, 4, 5);
//	PrintPoint(&pt1);
//	ResetPoint(&pt1); //0,0으로 초기화
//	PrintPoint(&pt1);
//}
```
```c
//#include <stdio.h>
//struct Point
//{
//	int x;
//	int y;
//};
//
//void PrintPoint(Point* p)
//
//{
//	printf("(%d, %d)\n", p->x, p->y);
//}
//void SetPoint(Point* p, int x, int y) //아아ㅏㅇ조졌네 이해가 안감.....................................................
//{
//	p->x = x;
//	p->y = y;
//}
//
//int main()
//
//{
//	Point pt1 = { 1,2 };
//
//	PrintPoint(&pt1);
//	SetPoint(&pt1,4,5);
//	PrintPoint(&pt1);
//	PrintPoint(&pt1);
//}

```
```c
//#include <stdio.h>
//struct Point
//{
//	int x;
//	int y;
//};
//
//void PrintPoint(Point* p)
//
//{
//	printf("(%d, %d)\n", p->x., p->y);
//}
//int main()
//
//{
//	Point pt1 = { 1,2 };
//
//	PrintPoint(&pt1)
//	printf("(%d, %d)\n", pt1.x., pt2.y);
//}
```

```c
#include <stdio.h>
struct Person //c++
{
	//char name[20]; //0
	char* name;//0 => 리터널 문자열을 저장 X
	int age;
};
int main()
{
	struct Person p1 = { "홍길동", 30 }; //홍길동 실행 중 변경 불가 할려면 힙 메모리를 넣고 그 힙메모리를 가리켜서 변경

	printf("name : %s, sge: %d\n", p1.name, p1.age); //오늘은 최근꺼랑 지금꺼만 일단 기억
}

//#include <stdio.h>
//struct Person
//{
//	char name[20];
//	int age;
//};
//int main()
//{
//	Person p1 = { "홍길동", 30 };
//
//	printf("name : %s, sge: %d\n", p1.name, p1.age); //오늘은 최근꺼랑 지금꺼만 일단 기억
//}

//#pragma warning(disable:4996) //오류 번호 허용
//#include <stdio.h>
//#include <string.h>
//#include <stdlib.h>
//
//int main()
//{
//	char* sarr[1000] = { 0 };
//	int countStr = 0;
//	int run = 1;
//
//	while (run)
//	{
//		char buf[100];
//
//		printf("문자열 입력 : ");
//		gets_s(buf, 100); //임시 저장을 해줌 ,,입력받아
//
//		// if (buf == "exit") 주소 비교
//		if (strcmp(buf, "exit") == 0) //문자열 비교
//			run = 0;
//		else
//		{
//			printf("string : %s\n", buf);
//			char* s = (char*)malloc(strlen(buf) + 1);
//			strcpy(s, buf);
//
//			sarr[countStr++] = s;
//		}
//	}
//
//	for (int i = 0; i < countStr; ++i)
//		printf("[%d] : %s\n", i, sarr[i]);
//
//	for (int i = 0; i < countStr; ++i)
//		free(sarr[i]);
//
//}
// 
// 
//#pragma warning(disable:4996) //오류 번호 허용
//#include <stdio.h>
//#include <string.h>
//#include <stdlib.h>
//
//int main()
//{
//	char* sarr[1000] = { 0 };
//	int countStr = 0;
//
//	while (1)
//	{
//		char buf[100];
//
//		printf("문자열 입력 : ");
//		gets_s(buf, 100); //임시 저장을 해줌 ,,입력받아
//
//		// if (buf == "exit") 주소 비교
//		if (strcmp(buf, "exit") == 0) //문자열 비교
//			break;
//		else
//		{
//			printf("string : %s\n", buf);
//			char* s = (char*)malloc(strlen(buf) + 1);
//			strcpy(s, buf);
//
//			sarr[countStr++] = s;
//		}
//	}
//
//	for (int i = 0; i < countStr; ++i)
//		printf("[%d] : %s\n", i, sarr[i]);
//
//	for (int i = 0; i < countStr; ++i)
//		free(sarr[i]);
//
//}

//#pragma warning(disable:4996) //오류 번호 허용
//#include <stdio.h>
//#include <string.h>
//#include <stdlib.h>
//
//int main()
//{
//	char* sarr[1000] = { 0 };
//	int countStr = 0;
//
//	while (1)
//	{
//		char buf[100];
//
//		printf("문자열 입력 : ");
//		gets_s(buf, 100); //임시 저장을 해줌 ,,입력받아
//
//		// if (buf == "exit") 주소 비교
//		if (strcmp(buf, "exit") == 0) //문자열 비교
//			break;
//		else
//		{
//			printf("string : %s\n", buf);
//			char* s = (char*)malloc(strlen(buf) + 1);
//			strcpy(s, buf);
//
//			sarr[countStr++] = s;
//		}
//	}
//
//	for (int i = 0; i < countStr; ++i)
//		printf("[%d] : %s\n", i, sarr[i]);
//}

//#pragma warning(disable:4996) //오류 번호 허용
//#include <stdio.h>
//#include <string.h>
//
//int main()
//{
//	char* sarr[1000] = { 0 };
//	int countStr = 0;
//
//	while (1)
//	{
//		char buf[100];
//
//		printf("문자열 입력 : ");
//		gets_s(buf, 100); //임시 저장을 해줌 ,,입력받아
//
//		// if (buf == "exit") 주소 비교
//		if (strcmp(buf, "exit") == 0) //문자열 비교
//			break;
//		else
//		{
//			printf("string : %s\n", buf);
//			sarr[countStr++] = buf;
//		}
//	}
//	
//	for (int i = 0; i < countStr; ++i)
//		printf("[%d] : %s\n", i, sarr[i]);
//}

//#pragma warning(disable:4996) //오류 번호 허용
//#include <stdio.h>
//#include <string.h>
//
//int main()
//{
//	while (1)
//	{
//		char buf[100];
//
//		printf("문자열 입력 : ");
//		gets_s(buf, 100); //임시 저장을 해줌 ,,입력받아
//
//		// if (buf == "exit") 주소 비교
//		if (strcmp(buf, "exit")==0) //문자열 비교
//			break;
//		printf("string : %s\n", buf);
//	}
//}

//#pragma warning(disable:4996) //오류 번호 허용
//#include <stdio.h>
//#include <string.h>
//
//int main()
//{
//	while (1)
//	{
//		char buf[100];
//
//		printf("문자열 입력 : ");
//		gets_s(buf, 100); //임시 저장을 해줌 ,,입력받아
//
//		// if (buf == "exit") 주소 비교
//		if (buf[0] == "exit"[0] &&
//			buf[1] == "exit"[1] &&
//			buf[2] == "exit"[2] &&
//			buf[3] == "exit"[3] &&
//			buf[4] == "exit"[4] &&
//			)
//			break;
//		printf("string : %s\n", buf); 
//	}
//}

//#pragma warning(disable:4996) //오류 번호 허용
//#include <stdio.h>
//#include <string.h>
//
//int main()
//{
//	const char* s1 = "ABC";
//	const char* s2 = "abc";
//
//	printf(" %d\n", strcmp(s1, s2)); //비교할때 각 문자 코드 값을 비교
//	printf(" %d\n", strcmp(s2, s1)); //비교할때 각 문자 코드 값을 비교
//	printf(" %d\n", strcmp("12345", "12345")); //비교할때 각 문자 코드 값을 비교
//}

//#pragma warning(disable:4996) //오류 번호 허용
//#include <stdio.h>
//#include <string.h>
//
//int main()
//{
//	const char* s1 = "ABC";
//	const char* s2 = "abc";
//
//	printf(" %d\n", strcmp(s1, s2)); //비교할때 각 문자 코드 값을 비교
//	printf(" %d\n", strcmp(s2, s1)); //비교할때 각 문자 코드 값을 비교
//	printf(" %d\n", strcmp("12345", "12345")); //비교할때 각 문자 코드 값을 비교
//}

//#pragma warning(disable:4996) //오류 번호 허용
//#include <stdio.h>
//#include <string.h>
//
//int main()
//{
//	//strcpy(복사), stract(덧붙이기), strcmp(비교), strlen(길이)
//	char buf[100] = "ABC";
//	const char* s = "Hello!";
//
//	printf("len : %d \n", strlen(buf));
//	printf("len : %d \n", strlen(s));
//}

//#pragma warning(disable:4996) //오류 번호 허용
//#include <stdio.h>
//#include <string.h>
//
//int main()
//{
//	//strcpy(복사), stract(덧붙이기), strcmp(비교), strlen(길이)
//	char buf[100]="ABC";
//	const char* s = "Hello!";
//
//	strcat(buf, s);
//	buf[0] = 'H';
//	printf("%s %s \n", buf, s);
//}

////#pragma warning(disable:4996)
//#include <stdio.h>
//#include <string.h>
//
//int main()
//{
//	//strcpy(복사), stract(덧붙이기), strcmp(비교), strlen(길이)
//	char buf[100];
//	const char* s = "Hello!";
//
//	strcpy_s(buf,100, s);
//	buf[0] = 'H';
//	printf("%s %s \n", buf, s);
//}

//#pragma warning(disable:4996)
//#include <stdio.h>
//#include <string.h>
//
//int main()
//{
//	//strcpy(복사), stract(덧붙이기), strcmp(비교), strlen(길이)
//	char buf[100];
//	const char* s = "Hello!";
//
//	strcpy(buf+1, s);
//	buf[0] = 'H';
//	printf("%s %s \n", buf, s);
//}

//#pragma warning(disable:4996)
//#include <stdio.h>
//#include <string.h>
//
//int main()
//{
//	//strcpy(복사), stract(덧붙이기), strcmp(비교), strlen(길이)
//	char buf[100];
//	const char* s = "Hello!";
//
//	strcpy(buf, s);
//	//strcpy(&buf[0], s);
//	printf("%s %s \n", buf, s);
//}

//#include <stdio.h>
//
//int main()
//{
//	char buf[100];
//
//	printf("문자열 입력: ");
//	gets_s(buf, 100);
//
//	printf("string  : %s\n", buf);
//}

//#include <stdio.h>
//
//int main()
//{
//	char buf[10] = "ABC"; //변경가능
//
//	char* s1 = buf;
//	const char* s2 = buf;
//
//	s1[1] = 'Z';
//	//s2[1] = 'Z';
//	printf("%s %s %s\n", s1, s2, buf);
//}

//#include <stdio.h>
//
//int main()
//{
//	char* s1 = "ABC";
//	const char* s2 = "ABC"; //변경불가 (싱수)
//
//}

//#include <stdio.h>
//
//int main()
//{
//	char* s1 = NULL;
//	const char* s2 = NULL;
//
//	char c = 'A';
//	s1 = &c;
//	s2 = &c;
//
//	*s1 = 'Z';
//	*s2 = 'Z';
//	printf("%c %c %c\n", *s1, *s2, c);
//}

//#include <stdio.h>
//
//int main()
//{
//	char s1[100] = "ABCD";
//	const char* s2 = "ABCD"; //문자를 사용할때 콘스트 필요
//	printf("string: %s\n", s1);
//	printf("string: %s\n", s2);
//}

//#include <stdio.h>
//struct Point
//{
//	int x;
//	int y;
//};
//
//void PrintPoint(Point* p)
//
//{
//	printf("(%d, %d)\n", p->x, p->y);
//}
//void SetPoint(Point* p, int x, int y) 
//{
//	p->x = p->y = 0;
//}
//void ResetPoint(Point* p)
//
//{
//	p->x = 0;
//	p->y = 0;
//}
//int main()
//
//{
//	Point pt1 = { 1,2 };
//
//	PrintPoint(&pt1);
//	SetPoint(&pt1, 4, 5);
//	PrintPoint(&pt1);
//	ResetPoint(&pt1); //0,0으로 초기화
//	PrintPoint(&pt1);
//}

//#include <stdio.h>
//struct Point
//{
//	int x;
//	int y;
//};
//
//void PrintPoint(Point* p)
//
//{
//	printf("(%d, %d)\n", p->x, p->y);
//}
//void SetPoint(Point* p, int x, int y) //아아ㅏㅇ조졌네 이해가 안감.....................................................
//{
//	p->x = x;
//	p->y = y;
//}
//
//int main()
//
//{
//	Point pt1 = { 1,2 };
//
//	PrintPoint(&pt1);
//	SetPoint(&pt1,4,5);
//	PrintPoint(&pt1);
//	PrintPoint(&pt1);
//}

//#include <stdio.h>
//struct Point
//{
//	int x;
//	int y;
//};
//
//void PrintPoint(Point* p)
//
//{
//	printf("(%d, %d)\n", p->x., p->y);
//}
//int main()
//
//{
//	Point pt1 = { 1,2 };
//
//	PrintPoint(&pt1)
//	printf("(%d, %d)\n", pt1.x., pt2.y);
//}

```