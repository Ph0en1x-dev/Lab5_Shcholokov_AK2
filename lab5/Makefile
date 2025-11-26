ifneq ($(KERNELRELEASE),)
# kbuild part
obj-m := hello1.o hello2.o
ccflags-y += -I$(src)/inc
else
# normal makefile
KDIR ?= $(HOME)/repos/linux-stable

default:
	$(MAKE) -C $(KDIR) M=$(PWD) modules

clean:
	$(MAKE) -C $(KDIR) M=$(PWD) clean

endif
