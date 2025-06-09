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