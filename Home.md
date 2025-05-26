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
## 3.Ex.202505.26 

* 태그 1
* 태그 2

```c
#include <stdio.h>
struct Point //포인트 구조체 정의
{
	int x;
	int y;
};
void PrintPoint(Point* p)
{
	printf("(%d, %d)\n", p->x, p->y);
}

int main()
{

	Point pt1 = { 2,3 };
	Point pt2 = { 4,5 };


	PrintPoint(&pt1);
	PrintPoint(&pt2);

}

//#include <stdio.h>
//struct Point //포인트 구조체 정의
//{
//	int x;
//	int y;
//};
//void PrintPoint(Point pt)
//{
//	printf("(%d, %d)\n", pt.x, pt.y);
//}
//
//int main()
//{
//
//	Point pt1 = { 2,3 };
//	Point pt2 = { 4,5 };
//
//
//	PrintPoint(pt1);
//	PrintPoint(pt2);
//	
//}

//#include <stdio.h>
//struct Point
//{
//	int x;
//	int y;
//};
//void PrintPoint(Point pt)
//{
//	printf("(%d, %d)\n", pt.x, pt.y);
//}
//int main()
//{
//
//	Point pt1 = { 2,3 };
//	Point pt2 = { 4,5 };
//
//	
//	PrintPoint(pt1);
//	printf("(%d, %d)\n", pt2.x, pt2.y);
//}

//#include <stdio.h>
//struct Point
//{
//	int x;
//	int y;
//};
//int main()
//{
//	
//	Point pt1 = { 2,3 };
//	Point pt2 = { 4,5 };
//
//	printf("(%d, %d)\n", pt1.x, pt1.y);
//	printf("(%d, %d)\n", pt2.x, pt2.y);
//}

//#include <stdio.h> 중요요ㅛ용용
//struct Point
//{
//	int x;
//	int y;
//};
//int main()
//{
//	int n = 10;
//	Point pt = { 2,3 };
//
//	printf("size: %d\n", sizeof(pt.x));
//	printf("size: %d\n", sizeof(pt));
//
//	int* p1 = &pt.x;
//	Point* p2 = &pt;
//	printf("size: %p %p\n", p1, p1+1);
//	printf("size: %p %p\n", p2, p2+1);
//}

//#include <stdio.h>
//struct Point
//{
//	int x;
//	int y;
//};
//int main()
//{
//	int n = 10;
//	Point pt = { 2,3 };
//	
//	printf("size: %d\n", sizeof(pt.x));
//	printf("size: %d\n", sizeof(pt));
//}

//#include <stdio.h>
//#include <stdlib.h>
//
//int* AllocIntArray(int capacity)
//{
//	return  (int*)malloc(sizeof(int) * capacity);
//}
//
//void InitIntArray(int* pa, int size)
//{
//	for (int i = 0; i < size; ++i)
//		pa[i] = i + 1;
//}
//void PrintIntArray(int* pa, int size)
//{
//	for (int i = 0; i < 10; ++i)
//		printf("data : %d\n", pa[i]);
//}
//void FreeIntArray(int* pa)
//{
//	free(pa);
//}
//int main()
//{
//	int* pa = AllocIntArray(10); //
//	InitIntArray(pa, 10);//생성
//	PrintIntArray(pa, 10);//사용
//	FreeIntArray(pa);//제거
//}

//#include <stdio.h>
//#include <stdlib.h>
//
//void AllocInt(int** pp)
//{
//	*pp = (int*)malloc(sizeof(int));
//}
//void AllocDouble(double** pp)
//{
//	*pp = (double*)malloc(sizeof(double));
//}
//
//void SetInt(int* p, int data)
//{
//	*p = data;
//}
//void SetDouble(double* p, double data)
//{
//	*p = data;
//}
//
//void PrintInt(int data)
//{
//	printf("int %d\n", data);
//}
//void PrintDouble(double data)
//{
//	printf("double %g\n", data);
//}
//
//void FreeInt(int* p)
//{
//	free(p);
//}
//void FreeDouble(double* p)
//{
//	free(p);
//}
//
//int main()
//{
//	int* pa = NULL;
//	double* pb = NULL;
//
//	AllocInt(&pa);
//	AllocDouble(&pb);
//
//	SetInt(pa, 10); //SetInt(&*pa, 10);
//	SetDouble(pb, 3.14);
//
//	PrintInt(*pa);
//	PrintDouble(*pb);
//
//	FreeInt(pa);
//	FreeDouble(pb);
//}

//#include <stdio.h>
//#include <stdlib.h>
//void AllocInt(int** pp)
//{
//	*pp = (int*)malloc(sizeof(int));
//
//void AllocDouble(double** pp)
//{
//	*pp =  (double*)malloc(sizeof(double));
//}
//
//void SetInt(int* p, int data)
//{
//	*p = data;
//}
//void SetDouble(double* p, double data)
//{
//	*p = data;
//}
//
//void PrintInt(int data)
//{
//	printf("int %d\n", *pa);
//}
//void PrintDouble(double data)
//{
//	printf("double %g\n", *pb);
//}
//
//void FreeInt(int* p)
//{
//	free(p);
//}
//void FreeDouble(double* p)
//{
//	free(p);
//}
//
//int main()
//{
//	int* pa = NULL;
//	double* pb = NULL;
//
//	AllocInt(&pa);
//	AllocDouble(&pb);
//
//	SetInt(pa, 10); //SetInt(&*pa, 10);
//	SetDouble(pb, 3.14);
//
//	PrintInt(*pa);
//	PrintDouble(*pb);
//
//	FreeInt(pa);
//	FreeDouble(pb);
//}

//#include <stdio.h>
//#include <stdlib.h>
//int* AllocInt()
//{
//	return (int*)malloc(sizeof(int));
//}
//double* AllocDouble()
//{
//	return (double*)malloc(sizeof(double));
//}
//
//void SetInt(int* p, int data)
//{
//	*p = data;
//}
//void SetDouble(double* p, double data)
//{
//	*p = data;
//}
//
//void PrintInt(int data)
//{
//	printf("int %d\n", *pa);
//}
//void PrintDouble(double data)
//{
//	printf("double %g\n", *pb);
//}
//
//void FreeInt(int* p)
//{
//	free(p);
//}
//void FreeDouble(double* p)
//{
//	free(p);
//}
//
//int main()
//{
//	int* pa = NULL;
//	double* pb = NULL;
//
//	pa = AllocInt();
//	pb = AllocDouble();
//
//	SetInt(pa, 10); //SetInt(&*pa, 10);
//	SetDouble(pb, 3.14);
//
//	PrintInt(*pa);
//	PrintDouble(*pb);
//
//	FreeInt(pa);
//	FreeDouble(pb);
//}

//#include <stdio.h>
//#include <stdlib.h>
//int main()
//{
//	int* pa = NULL;
//	double* pb = NULL;
//	pa = (int*) malloc(sizeof(int)); //두번째가 있어야 사용가느ㅐㅇ
//	pb = (double*) malloc(sizeof(double)); //표준 라이브러리 함수(?)
//	
//	*pa = 10;
//	*pb = 3.14;
//
//	printf(" int : %d\n", *pa); //Sack만 사라짐 
//	printf(" double : %g\n", *pb); //아직까지 힙은 사라지지 않음.
//
//	free(pa); //heap이 사라짐	
//	free(pb); //heap이 사라짐
```