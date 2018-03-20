# 크로스 컴파일
## 준비
### 참고 사이트
http://ftp.gnu.org/gnu/gdb
> 원하는 버전을 고른다.<br />

<br />

### 다운로드
`$wget http://ftp.gnu.org/gnu/gdb/선택한버전`
> ex) `$wget http://ftp.gnu.org/gnu/gdb/gdb-8.0.1.tar.gz`<br />

<br />

### 압축풀기
`$tar xvzf gdb-8.0.1.tar.gz`

<br />

### 목적에 따라 파일 복사
1.`$cp -r gdb-8.0.1 gdb`
    > 호스트환경 디버깅용<br />


2.`$cp -r gdb gdb_cross`
    > 크로스 디버깅용<br />

<br />

### 컴파일러 설치
 > 타겟보드에 맞는 컴파일러 버전 설치<br />


1. `$sudo apt-get install gcc-arm-linux-gnueabihf`
2. `$sudo apt-get install g++-arm-linux-gnueabihf`

<br />

## 크로스 디버깅 환경설정
### **HOST**
#### GDB
##### 설치시
1. `$cd ./gdb_cross`
2. `$./configure --target=타겟보드의 gcc버전`
    > ex) `$./configure --target=arm-linux-gnueabihf`<br />

3. `$make`
4. `$sudo make install`
5. `$sudo cp ./gdb/gdb /usr/bin/gdb_cross`
6. `$sudo rm /usr/bin/gdb`
7. 호스트용 설치폴더에 들어가서 호스트용 gdb설치

<br />

##### CLI
1. `$gdb_cross 디버깅대상파일`
    > **주의** : 디버깅대상파일은 호스트와 타겟이 같은 파일이어야 함.<br />
    > ex) `$gdb_cross ./setcon`<br />

<br />

##### gdb 실행 시
1. `gdb$set sysroot 디버깅할 파일을 make할 때 설정한 sysroot`
2. `gdb$target remote 타겟보드IP:포트번호`
    > ex)`gdb$target remote 192.168.0.82:3333`<br />

<br />

##### 다시 설치할 때
1. `$sudo make uninstall`
2. `$make clean`
3. `$rm Makefile`
4. `$./configure --target=~~~~`부터 다시 수행

<br />

<br />

### **TARGET**
#### GDB Server
##### 설치시
1. `$cd gdb/gdb/gdbserver`
2. `$./configure --host=타겟보드의 gcc버전`
    > ex) `$./configure --host=arm-linux-gnueabihf`<br />

3. `$make`
4. `$scp ./gdbserver 사용자명@타겟보드IP:저장경로`

<br />

##### CLI
1. `$./gdbserver 타겟보드IP:포트번호 디버깅대상파일경로`
    > ex)`$gdbserver 192.168.0.82:/mnt/flash/jgchoi/ ./setcon`<br />

2. 먼저 타겟보드에서 gdbserver를 실행한 후 호스트에서 gdb_cross 실행

<br />