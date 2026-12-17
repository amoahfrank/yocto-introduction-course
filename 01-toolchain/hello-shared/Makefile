CROSS_COMPILE ?= aarch64-linux-gnu-

CC     := $(CROSS_COMPILE)gcc
CFLAGS ?= -O2
CFLAGS += -Wall -Wextra

APP      := hello
LIB_NAME := message
LIB      := lib$(LIB_NAME).so

APP_OBJS := main.o
LIB_OBJS := message.o

.PHONY: all clean
.DELETE_ON_ERROR:

all: $(LIB) $(APP)

message.o: message.c message.h
	$(CC) $(CFLAGS) -fPIC -c $< -o $@

$(LIB): $(LIB_OBJS)
	$(CC) $(LDFLAGS) -shared -Wl,-soname,$(LIB) $^ -o $@

main.o: main.c message.h
	$(CC) $(CFLAGS) -c $< -o $@

$(APP): $(APP_OBJS) $(LIB)
	$(CC) $(LDFLAGS) $(APP_OBJS) -L. -l$(LIB_NAME) -Wl,--enable-new-dtags,-rpath,'$$ORIGIN' -o $@

clean:
	$(RM) $(APP) $(LIB) $(APP_OBJS) $(LIB_OBJS)
