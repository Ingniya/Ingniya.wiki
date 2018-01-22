# 포인터
> 참고 : 코딩도장

## 기초
`int *p`
> p는 주소값을 저장하는 '명'이다.

<br />

```c
int *p -> int *(p)
```
> \- *은 명 'p'가 주소값을 저장한다는 의미
> \- 그 주소값은 int형

<br />

`continue`
```c
while(1)
{
   continue;
   .
   .
   .
}
```
> continue 밑의 코드는 무시한다.<br />
> 반복문에서 굳이 실행이 불필요한 인덱스에서 사용<br />

<br />

## const
```c
const char *str;
```
> str이 담고 있는 주소는 바꿀 수 있다.<br />
> \-> `str = &c` (O)<br /><br />
> **하지만!! 해당 주소가 담고 있는 데이터를 바꿀 수 없다!!**<br />
> \-> `*str = 'a'` (X)<br />

```c
char* const str;
```
> 해당 주소가 담고 있는 데이터는 바꿀 수 있다<br />
> \-> `*str = 'a'` (O)<br /><br />
> **하지만!!!! str이 담고 있는 주소는 바꿀 수 없다!!!!**<br />
> \-> `str = &a` (X)<br />

<br />

## 함수 포인터
`int (*fp)(int a, int b)`
> fp 또한 주소값을 저장하는 '명'이다.

<br />

```c
int (*fp)(int a, int b)
-> int (int a, int b) (*(fp))
```

> \- 역시 *은 명 'fp'가 주소값을 저장한다는 의미<br />
> \- 그 주소값은 int (int a, int b)형<br />
> \- 즉, 함수의 주소값을 반환한다는 것

<br />

## 심화1
### 함수의 주소값을 반환하는 함수포인터
```c
int add(int a, int b)
{
	return a+b;
}

int (*getAdd())(int a, int b)
{
	return add;
}

int main()
{
	printf("4+1 : %d\n", getAdd()(4,1));

	return 0;
}
```

<br />

```c
int (*getAdd())(int a, int b)
  -> int (int a, int b)(*(getAdd()))
```
> \- 이 다음에 오는 {}는 getAdd()의 동작에 대한 정의<br />
> \- *으로 getAdd()는 주소값을 반환하는 함수<br />
> \- 반환하는 주소값은 위의 타입의 함수의 주소값

<br />

```c
getAdd()(4,1)
-> add(4,1)
```


## 심화2
### 심화1을 좀 더 풀어서~!
```c
int add(int a, int b)
{
	return a+b;
}

int *getAdd()
{
	return add;
}

int main()
{
	int (*fp)(int a, int b);
   
   fp = getAdd();
   
   printf("8 + 9 = %d", fp(8,9));
   
   return 0;
}
```

<br />
 
```c
fp(8,9)
-> add(8,9)
//fp == getAdd() == add
```

## 심화3
### 과연 그냥 변수의 주소값도 반환이 될까?
```c
int num = 5;

int *getNum()
{
	return &num;
}

int main()
{
	printf("Num : %d\n\n", *getNum());

	return 0;
}
```

<br />

```c
*getNum()
-> *(&Num)
-> Num
```

## 심화4
### 그럼 과연 이건???
```c
int num = 5;

int (*getNum())(int a, int b)
{
	return &num
}

int main()
{
	printf("Num : %d",**(getNum()));
   //printf("Num : %d", *(getNum()(1,4)));

	return 0;
}
```

<br />

```c
printf("Num : %d",**(getNum()));
```
> 이상한 값이 나온다...


<br />
 
```c
printf("Num : %d", *(getNum()(1,4)));
```
> 컴파일 시 문법 오류