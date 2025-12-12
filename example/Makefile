# 定义 DEDISP_HOME 为安装目录
DEDISP_HOME ?= /home/zjlab/workspaces/software/dedisp_G

# 编译器选项
NVCC = nvcc

# 编译标志
CFLAGS := -Xcompiler -Wall -O0 -g
INCLUDE := -I$(DEDISP_HOME)/include
LIB := -L$(DEDISP_HOME)/lib -ldedisp -lm

# 源文件和目标文件
SOURCES := testdedisp.c gasdev.c ran1.c
TARGET := testdedisp

# 默认目标
all: $(TARGET)

# 链接生成可执行文件
$(TARGET): $(SOURCES)
	$(NVCC) $(CFLAGS) $(INCLUDE) $(LIB) -o $(TARGET) $(SOURCES)

# 清理生成的文件
clean:
	rm -f $(TARGET)