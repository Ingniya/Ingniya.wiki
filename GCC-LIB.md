# LIB_readline
> 참조<br />
> \- http://www.delorie.com/gnu/docs/readline/rlman_1.html<br />
> \- https://tiswww.case.edu/php/chet/readline/readline.html<br />
## 설치법
`$sudo apt-get install libreadline6 libreadline6-dev`

<br />

## 데이터타입
### ▶ `typedef char *rl_compentry_func_t(const char *, int);`

<br />

### ▶ `const char *rl_readline_name`
* readline라이브러리를 쓰는 어플리케이션에 이름붙이는 거
* 나중에 inputrc에서 쓰인다.

<br />




<br /><br />

## 함수
### ▶ `char *readline(const char *prompt)`
* prompt문자열을 기본적으로 출력하고 이후 입력된 문자열의 주소를 반환한다.
* 반드시 종료 전 `free()`를 해줘야한다.
```c
ex) char *line = readline("Enter a line : ");
if(!line) break;
.
.
.
free(line);
```

<br />

### ▶ `add_history()`
* 입력받았던 문자열들(명령)을 기록한다.

<br />

### ▶ `rl_compentry_func_t *rl_completion_entry_function`
* 커맨드 완성 기능에 대한 함수

<br />

### ▶ `int rl_on_new_line(void)`
* 커맨드라인을 추가로 새롭게 다시 띄운다

<br />

### ▶ `int rl_insert_text(const char *text)`
* 해당 커서부분에 text 문자열을 이어 붙이는데 커맨드라인을 새로 생성 후 붙인 걸 출력한다.


<br /><br />



