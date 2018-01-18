# 여러 소스파일로 모듈만들 때
```makefile
obj-m += test.o
test-objs := sk.o jg.o

KDIR := /lib/modules/$(SHELL uname -r)/build

all:
(tab) make -C $(KDIR) M=S(PWD) modules

clean:
(tab) make -C $(KDIR) M=$(PWD) clean
```

