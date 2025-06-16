```c

#pragma warning(disable: 4996)
#include <stdio.h>
#include <string.h>
#include <stdlib.h>
#include <conio.h>

struct StringArray
{
	char* s[1000];
	int count = 0;
};

void PrintMenu()
{
	printf("1. 문자열 입력\n");
	printf("2. 문자열 출력\n");
	printf("3. 문자열 검색\n");
	printf("4. 문자열 삭제\n");
	printf("0. 프로그램 종료\n");
	printf("\n");
}
void FreeStringArray(StringArray* ps)
{
	for (int i = 0; i < ps->count; ++i)
		free(ps->s[i]);
}
int main()
{
	StringArray sa = { 0 };
	int run = 1;

	while (run)
	{
		PrintMenu();
		printf("선택 메뉴: ");
		char c = getchar();
		while (getchar() != '\n'); // 버퍼 비우기)
		switch (c)
		{
		case'1':
		{
			char buf[1000];
			printf(" 문자열 입력 : ");
			gets_s(buf, 1000);
			if (strcmp("exit", buf) == 0)
				break;

			sa.s[sa.count] = (char*)malloc(strlen(buf) + 1);
			strcpy(sa.s[sa.count], buf);
			++sa.count;
		}
		break;
		case'2':
		{
			for (int i = 0; i < sa.count; ++i)

				printf("string[%d] : %s\n", i, sa.s[i]);

		}
		break;
		case '3':
		{
			char buf[1000];
			printf("검색할 문자열 입력 : ");
			gets_s(buf, 1000);
			for (int i = 0; i < sa.count; ++i)
			{
				if (strcmp(sa.s[i], buf) == 0)
				{
					printf("찾은 문자열은 %d index에 존재\n", i);
					break;
				}
			}

		}
		break;
		case '4':
		{
			char buf[1000];
			printf("삭제할 문자열 입력 : ");
			gets_s(buf, 1000);
			for (int i = 0; i < sa.count; ++i)
			{
                             if (strcmp(sa.s[i], buf) == 0)
                             {
				free(sa.s[i]); //메모리 해제
				for (int j = i; j < sa.count - 1; ++j) //뒤로 당기기
					sa.s[j] = sa.s[j + 1];
				sa.s[sa.count - 1] = NULL; //마지막은 NULL로 초기화
				--sa.count; //카운트 감소
				printf("문자열 '%s' 삭제 완료!\n", buf);
				break;
                             }

			}
		}
		break;
		case '0':
			run = 0;
			break;
		}
	}
	FreeStringArray(&sa);
}

```
```c
#pragma warning(disable:4996) // 연습
#include <stdio.h>
#include <string.h>
#include <stdlib.h>
#include <conio.h>
struct StringArray //묶어서 부르는 형식
{
	char* s[1000];
	int count = 0;
};

void PrintMenu()
{
	printf("1. 문자열 입력\n");
	printf("2. 문자열 출력\n");
	printf("3. 문자열 검색\n");
	printf("4. 문자열 삭제\n");
	printf("0. 문자열 프로그램 종료\n");
	printf("\n");
}
void FreeStringArray(StringArray* ps)
{
	for (int i = 0; i < ps->count; ++i)
		free(ps->s[i]);
}
int main()
{
	StringArray sa = { 0 }; //초기화
	int run = 1;

	while (run)
	{
		PrintMenu();

		printf("선택 메뉴: ");
		char c = getchar();
		switch (c)
		{
		case '1':
		{
			printf("문자열 입력: ");
			char buf[1000];
			gets_s(buf, 1000);
			if (strcmp("exit", buf) == 0)
				break;

			sa.s[sa.count] = (char*)malloc(strlen(buf) + 1);
			strcpy(sa.s[sa.count], buf);
			++sa.count;
		}
		break;
		case '2':
		{
			for (int i = 0; i < sa.count; ++i)
				printf("string[%d] : %s\n", i, sa.s[i]);
		}
		break;
		case '3':
		{
			char buf[1000];
			printf("검색할 문자열 입력: ");
			gets_s(buf, 1000);
			for (int i = 0; i < sa.count; ++i)
			{
				if (strcmp(sa.s[i], buf) == 0);
				{
					printf(" 찾은 문자열은 %d index 에 존재!\n", i);
					break;
				}
			}
		}
		break;
		case '4': //삭제를 어케 하는지 공부좀 해봐
			break;
		case '0':
			run = 0;
			break;
		}
	}

	FreeStringArray(&sa);
}

//#pragma warning(disable:4996) // 연습 여기까지지 시험도
//#include <stdio.h>
//#include <string.h>
//#include <stdlib.h>
//#include <conio.h>
//struct StringArray //묶어서 부르는 형식
//{
//	char* s[1000];
//	int count = 0;
//};
//
//void PrintMenu()
//{
//	printf("1. 문자열 입력\n");
//	printf("2. 문자열 출력\n");
//	printf("3. 문자열 검색\n");
//	printf("4. 문자열 삭제\n");
//	printf("0. 문자열 프로그램 종료\n");
//	printf("\n");
//}
//
//int main()
//{
//	StringArray sa = { 0 }; //초기화
//	int run = 1;
//
//	while (run) 
//	{
//		PrintMenu();
//
//		printf("선택 메뉴: ");
//		char c = getchar();
//		switch (c)
//		{
//		case '1':
//		{
//			printf("문자열 입력: ");
//			char buf[1000];
//			gets_s(buf, 1000);
//			if (strcmp("exit", buf) == 0)
//				break;
//
//			sa.s[sa.count] = (char*)malloc(strlen(buf) + 1);
//			strcpy(sa.s[sa.count], buf);
//			++sa.count;
//		}
//		break;
//		case '2':
//		{
//			for (int i = 0; i < sa.count; ++i)
//				printf("string[%d] : %s\n", i, sa.s[i]);
//		}
//		break;
//		case '3':
//		{
//			char buf[1000];
//			printf("검색할 문자열 입력: ");
//			gets_s(buf, 1000);
//			for (int i = 0; i < sa.count; ++i)
//			{
//				if (strcmp(sa.s[i], buf) == 0);
//				{
//					printf(" 찾은 문자열은 %d index 에 존재!\n", i);
//					break;
//				}
//			}
//		}
//		break;
//		case '4': //삭제를 어케 하는지 공부좀 해봐
//			break;
//		case '0':
//			run = 0;
//			break;
//		}
//	}
//
//	for (int i = 0; i < sa.count; ++i)
//		free(sa.s[i]);
//}
//#pragma warning(disable:4996) // 연습
//#include <stdio.h>
//#include <string.h>
//#include <stdlib.h>
//#include <conio.h>
//void PrintMenu()
//{
//	printf("1. 문자열 입력\n");
//	printf("2. 문자열 출력\n");
//	printf("3. 문자열 검색\n");
//	printf("4. 문자열 삭제\n");
//	printf("0. 문자열 프로그램 종료\n");
//	printf("\n");
//}
//
//int main()
//{
//	char* s[1000] = { NULL };
//	int count = 0;
//	int run = 1;
//
//	while (run) //= while
//	{
//		PrintMenu();
//
//		printf("선택 메뉴: ");
//		char c = getchar();
//		switch (c)
//		{
//		case '1':
//		{
//			printf("문자열 입력: ");
//			char buf[1000];
//			gets_s(buf, 1000);
//			if (strcmp("exit", buf) == 0)
//				break;
//
//			s[count] = (char*)malloc(strlen(buf) + 1);
//			strcpy(s[count], buf);
//			++count;
//		}
//		break;
//		case '2':
//		{
//			for (int i = 0; i < count; ++i)
//				printf("string[%d] : %s\n", i, s[i]);
//		}
//		break;
//		case '3':
//		{
//			char buf[1000];
//			printf("검색할 문자열 입력: ");
//			gets_s(buf, 1000);
//			for (int i = 0; i < count; ++i)
//			{
//				if(strcmp(s[i], buf) == 0);
//				{
//					printf(" 찾은 문자열은 %d index 에 존재!\n", i);
//					break;
//				}
//			}
//		}
//			break;
//		case '4': //삭제를 어케 하는지 공부좀 해봐
//			break;
//		case '0':
//			run = 0;
//			break;
//		}
//	}
//
//	for (int i = 0; i < count; ++i)
//		free(s[i]);
//}

//#pragma warning(disable:4996) // 연습
//#include <stdio.h>
//#include <string.h>
//#include <stdlib.h>
//#include <conio.h>
//
//int main()
//{
//	int arr[10] = { 10, 20,30,40,50 };
//	int count = 5;
//
//	for (int i = 0; i < count; ++i)
//		printf("[%d] : %d\n", i, arr[i]);
//
//	int delIndex = 1;
//	for (int i = delIndex; i < count -1; ++i)
//	arr[i] = arr[i+1];
//
//	--count; //카운터가 하나 줄음
//
//	for (int i = 0; i < count; ++i)
//		printf("[%d] : %d\n", i, arr[i]);
//}

//#pragma warning(disable:4996) // 연습
//#include <stdio.h>
//#include <string.h>
//#include <stdlib.h>
//#include <conio.h>
//
//int main()
//{
//	int arr[10] = { 10, 20,30,40,50 };
//	int count = 5;
//
//	for (int i = 0; i < count; ++i)
//		printf("[%d] : %d\n", i, arr[i]);
//
//	int delIndex = 1;
//	arr[1] = ar[2];
//	arr[2] = ar[3];
//	arr[3] = ar[4];
//	
//	--count; //카운터가 하나 줄음
//
//	for (int i = 0; i < count; ++i)
//		printf("[%d] : %d\n", i, arr[i]);
//}


//#pragma warning(disable:4996) // 연습
//#include <stdio.h>
//#include <string.h>
//#include <stdlib.h>
//#include <conio.h>
//
//int main()
//{
//	int arr[10] = { 10, 20,30,40,50 };
//	int count = 5;
//
//	for (int i = 0; i < count; ++i)
//		printf("[%d] : %d\n", i, arr[i]);
//
//	int delIndex = 1;
//	arr[delIndex] = arr[count - 1];
//	--count; //카운터가 하나 줄음
//
//	for (int i = 0; i < count; ++i)
//		printf("[%d] : %d\n", i, arr[i]);
//}

//#pragma warning(disable:4996) // 연습
//#include <stdio.h>
//#include <string.h>
//#include <stdlib.h>
//#include <conio.h>
//void PrintMenu()
//{
//	printf("1. 문자열 입력\n");
//	printf("2. 문자열 출력\n");
//	printf("3. 문자열 검색\n");
//	printf("4. 문자열 삭제\n");
//	printf("0. 문자열 프로그램 종료\n");
//	printf("\n");
//}
//
//int main()
//{
//	char* s[1000] = { NULL };
//	int count = 0;
//	int run = 0;
//
//	while (run) //= while
//	{
//		PrintMenu();
//
//		printf("선택 메뉴: ");
//		char c = getchar();
//		switch (c)
//		{
//		case '1':
//		{
//			printf("문자열 입력: ");
//			char buf[1000];
//			gets_s(buf, 1000);
//			if (strcmp("exit", buf) == 0)
//				break;
//
//			s[count] = (char*)malloc(strlen(buf) + 1);
//			strcpy(s[count], buf);
//			++count;
//		}
//		break;
//		case '2':
//		{
//			for (int i = 0; i < count; ++i)
//				printf("string[%d] : %s\n", i, s[i]);
//		}
//		break;
//		case '3':
//		{
//			char buf[1000];
//			printf("검색할 문자열 입력: ");
//			gets_s(buf, 1000);
//			for (int i = 0; i < count; ++i);
//			{
//				if(strcmp(s[i], buf) == 0);
//				{
//					printf(" 찾은 문자열은 %d index 에 존재!\n", i);
//					break;
//				}
//			}
//		}
//			break;
//		case '4': //삭제를 어케 하는지 공부좀 해봐
//			break;
//		case '0':
//			run = 0;
//			break;
//		}
//	}
//
//	for (int i = 0; i < count; ++i)
//		free(s[i]);
//}

//
//#pragma warning(disable:4996) // 연습
//#include <stdio.h>
//#include <string.h>
//#include <stdlib.h>
//#include <conio.h>
//void PrintMenu()
//{
//	printf("1. 문자열 입력\n");
//	printf("2. 문자열 출력\n");
//	printf("3. 문자열 검색\n");
//	printf("4. 문자열 삭제\n");
//	printf("0. 문자열 프로그램 종료\n");
//	printf("\n");
//}
//
//int main()
//{
//	char* s[1000] = { NULL };
//	int count = 0;
//	int run = 0;
//
//	while(run) //= while
//	{
//		PrintMenu();
//
//		printf("선택 메뉴: ");
//		char c = getchar();
//		switch (c)
//		{
//		case '1':
//		{
//			printf("문자열 입력: ");
//			char buf[1000];
//			gets_s(buf, 1000);
//			if (strcmp("exit", buf) == 0)
//				break;
//
//			s[count] = (char*)malloc(strlen(buf) + 1);
//			strcpy(s[count], buf);
//			++count;
//		}
//		break;
//		case '2':
//		{
//			for (int i = 0; i < count; ++i)
//				printf("string[%d] : %s\n", i, s[i]);
//		}
//			break;
//		case '3':
//			break;
//		case '4':
//			break;
//		case '0':
//			run = 0;
//		    break;
//		}
//	}
//
//	for (int i = 0; i < count; ++i)
//		printf("string[%d] : %s\n", i, s[i]);
//
//	for (int i = 0; i < count; ++i)
//		free(s[i]);
//}

//#pragma warning(disable:4996) // 연습
//#include <stdio.h>
//#include <string.h>
//#include <stdlib.h>
//void PrintMenu()
//{
//	printf("1. 문자열 입력\n");
//	printf("2. 문자열 출력\n");
//	printf("3. 문자열 검색\n");
//	printf("4. 문자열 삭제\n");
//	printf("0. 문자열 프로그램 종료\n");
//	printf("\n");
//}
//
//int main()
//{
//	char* s[1000] = { NULL };
//	int count = 0;
//
//	while(run) //= while
//	{
//		PrintMenu();
//
//		printf("선택 메뉴: ");
//		char c = getchar();
//		switch (c)
//		{
//		case '1';
//		{
//			printf("문자열 입력: ");
//			char buf[1000];
//			gets_s(buf, 1000);
//			if (strcmp("exit", buf) == 0)
//				break;
//
//			s[count] = (char*)malloc(strlen(buf) + 1);
//			strcpy(s[count], buf);
//			++count;
//		}
//			break;
//			case '2';
//				break;
//			case '3';
//				break;
//			case '4';
//				break;
//			case '0';
//			    run = 0;
//				break;
//		}
//	}
//
//	for (int i = 0; i < count; ++i)
//		printf("string[%d] : %s\n", i, s[i]);
//
//	for (int i = 0; i < count; ++i)
//		free(s[i]);
//}

//#pragma warning(disable:4996) // 연습
//#include <stdio.h>
//#include <string.h>
//#include <stdlib.h>
//
//int main()
//{
//	char* s[1000] = { NULL };
//	int count = 0; //데이터가 없다
//
//	for (;;) //= while
//	{
//		printf("문자열 입력: ");
//		char buf[1000];
//		gets_s(buf, 1000);
//		if (strcmp("exit", buf) == 0)
//			break;
//
//		s[count] = (char*)malloc(strlen(buf) + 1);//힙 생성
//		strcpy(s[count], buf);//복사
//		++count;
//	}
//	for (int i = 0; i < count; ++i)
//		printf("string[%d] : %s\n", i, s[i]);
//
//	for (int i = 0; i < count; ++i)
//		free(s[i]);
//}

```
검색 cmd-dir-vid-exit
```c
#pragma warning(disable:4996) // 연습
#include <stdio.h>
#include <string.h>
#include <stdlib.h>

int main()
{
	char* s[1000] = { NULL };
	int count = 0; //데이터가 없다
	for (int i = 0 ; i < 5 ; ++i)
	{
		printf("문자열 입력: ");
		char buf[1000];
		gets_s(buf, 1000);
		s[count] = (char*)malloc(strlen(buf) + 1);//힙 생성
		strcpy(s[count], buf);//복사
		++count;
	}
	for (int i = 0; i < count; ++i)
		printf("string[%d] : %s\n", i, s[i]);

	for (int i = 0; i < count; ++i)
		free(s[i]);
}

//#pragma warning(disable:4996) // 연습
//#include <stdio.h>
//#include <string.h>
//#include <stdlib.h>
//int main()
//{
//	char* s[1000] = { NULL };
//	int count = 0; //데이터가 없다
//
//	printf("문자열 입력: ");
//	char buf[1000];
//	gets_s(buf, 1000);
//	s[count] = (char*)malloc(strlen(buf) + 1);
//	strcpy(s[count], buf);
//	++count;  
//
//	printf("문자열 입력: ");
//	gets_s(buf, 1000);
//	s[count] = (char*)malloc(strlen(buf) + 1);
//	strcpy(s[count], buf);
//	++count; 
//
//	printf("문자열 입력: ");
//	gets_s(buf, 1000);
//	s[count] = (char*)malloc(strlen(buf) + 1);
//	strcpy(s[count], buf);
//	++count;
//
//	for (int i = 0; i < count; ++i)
//		printf("string[%d] : %s\n", i, s[i]); 
//
//	for (int i = 0; i < count; ++i)
//		free(s[i]);
//	//free(s[1]);
//}

//#pragma warning(disable:4996) // 연습
//#include <stdio.h>
//#include <string.h>
//#include <stdlib.h>
//int main()
//{
//	char* s[1000] = { NULL };
//	int count = 0; //데이터가 없다
//
//	printf("문자열 입력: ");
//	char buf[1000];
//	gets_s(buf, 1000);
//
//	//int a[10];-> 2개
//
//
//	s[0] = (char*)malloc(strlen(buf) + 1);
//	strcpy(s[count], buf);
//	++count;   //1개, 저장되어야 하는 인덱스의 위치
//
//	printf("문자열 입력: ");
//	gets_s(buf, 1000);
//
//
//	s[1] = (char*)malloc(strlen(buf) + 1);
//	strcpy(s[count], buf);
//	++count; //2개
//
//	for (int i = 0; i < count; ++i)
//		printf("string[%d] : %s\n", i, s[i]); //카운터 갯수와 같음
//	//
//	// printf("string[%d] : %s\n",i, s[i]);
//
//	for (int i = 0; i < count; ++i)
//		free(s[i]);
//	//free(s[1]);
//}
```
```c
#pragma warning(disable:4996) // 연습
#include <stdio.h>
#include <string.h>
#include <stdlib.h>
int main()
{

	printf("문자열 입력: ");
	char buf[1000];
	gets_s(buf, 1000);

	//int a[10];-> 2개

	char* s1[2] = { NULL };
	s[0] = (char*)malloc(strlen(buf) + 1);
	strcpy(s[0], buf);

	printf("문자열 입력: ");
	gets_s(buf, 1000);

	char* s[1] = { NULL };
	s[1] = (char*)malloc(strlen(buf) + 1);
	strcpy(s[1], buf);

	printf("string : %s\n", s[0]);
	printf("string : %s\n", s[1]);

	free(s[0]);
	free(s[1]);
}

//#pragma warning(disable:4996) // 연습
//#include <stdio.h>
//#include <string.h>
//#include <stdlib.h>
//int main()
//{
//	
//	printf("문자열 입력: ");
//	char buf[1000]; 
//	gets_s(buf, 1000);
//	
//	char* s1 = NULL;
//	s1 = (char*)malloc(strlen(buf) + 1); 
//	strcpy(s1, buf);
//
//	printf("문자열 입력: ");
//	gets_s(buf, 1000);
//
//	char* s2 = NULL;
//	s2 = (char*)malloc(strlen(buf) + 1);
//	strcpy(s2, buf);
//	
//	printf("string : %s\n", s1);
//	printf("string : %s\n", s2);
//	
//	free(s1);
//	free(s2);
//}

//#pragma warning(disable:4996)
//#include <stdio.h>
//#include <string.h>
//#include <stdlib.h>
//int main()
//{
//	//1) 사용자 입력 받아_교수님
//	printf("문자열 입력: ");
//	char buf[1000]; // buffer 임시로 만든 메모리/ 데이터를 보관하는 용도로 쓰지 않음
//	gets_s(buf, 1000);
//	//2) 힙메모리(데이터 생성) 문자열 복사_교수님
//	//malloc() strcpy()
//	char* s = NULL;
//	s = (char*)malloc(strlen(buf) + 1); //+1로 해야 6메모리가 됨 안하면 5임
//
//	strcpy(s, buf);
//	//s[0] = buf[0];
//	//s[1] = buf[1];
//	//s[2] = buf[2];
//	//s[3] = buf[3];
//	//s[4] = buf[4];
//	//s[5] = buf[5];
//
//
//	//3) 문자열 출력_교수님
//	//printf("string : %s\n", buf);
//	printf("string : %s\n", s);
//	//4) 힙 메모리 해제_교수님
//	free(s);
//}

//#pragma warning(disable:4996)
//#include <stdio.h>
//#include <string.h>
//#include <stdlib.h>
//int main()
//{
//	//1) 사용자 입력 받아_교수님
//	printf("문자열 입력: ");
//	char buf[1000]; // buffer 임시로 만든 메모리/ 데이터를 보관하는 용도로 쓰지 않음
//	gets_s(buf, 1000);
//	//2) 힙메모리(데이터 생성) 문자열 복사_교수님
//	//malloc() strcpy()
//	char* s = NULL;
//	s = (char*)malloc(strlen(buf)+1); //+1로 해야 6메모리가 됨 안하면 5임
//
//	strcpy(s, buf);
//	//s[0] = buf[0];
//	//s[1] = buf[1];
//	//s[2] = buf[2];
//	//s[3] = buf[3];
//	//s[4] = buf[4];
//	//s[5] = buf[5];
//	 
//	
//	//3) 문자열 출력_교수님
//	printf("string : %s\n", buf);
//	printf("string : %s\n", s);
//	//4) 힙 메모리 해제_교수님
//}


//#include <stdio.h>
//#include <string.h>
//#include <stdlib.h>
//
//int main()
//{
//	//1) 사용자 입력 받아_교수님
//	printf("문자열 입력: ");
//	char buf[1000]; // buffer 임시로 만든 메모리/ 데이터를 보관하는 용도로 쓰지 않음
//	gets_s(buf, 1000);
//	//2) 힙메모리(데이터 생성) 문자열 복사_교수님
//	//malloc() strcpy()
//	char* s = NULL;
//	s = (char*)malloc(6);
//	s[0] = buf[0];
//	s[1] = buf[1];
//	s[2] = buf[2];
//	s[3] = buf[3];
//	s[4] = buf[4];
//	s[5] = buf[5];
//	//3) 문자열 출력_교수님
//	printf("string : %s\n", buf);
//	printf("string : %s\n", s);
//	//4) 힙 메모리 해제_교수님
//}

//#include <stdio.h>
//#include <string.h>
//#include <stdlib.h>
//
//int main()
//{
//	//1) 사용자 입력 받아_교수님
//	printf("문자열 입력: ");
//	char buf[1000];
//	gets_s(buf, 1000);
//	//2) 힙메모리 문자열 복사_교수님
//	
//	//3) 문자열 출력_교수님
//	printf("string : %s\n", buf);
//	//4) 힙 메모리 해제_교수님
//}

```