PROGRAM = reverse_test

CC = gcc
CFLAGS = -Wall -Wextra -Werror -std=c11

CFLAGS_COV = -fprofile-arcs -ftest-coverage
LDFLAGS_COV = -fprofile-arcs

SOURCES = reverse.c reverse_test.c
OBJS := $(patsubst %.c, %.o, ${SOURCES})

ut: objs test run

objs: $(SOURCES)
	$(CC) -c $(CFLAGS) $(CFLAGS_COV) $(SOURCES)

test: $(OBJS)
	$(CC) $(LDFLAGS_COV) $(OBJS) -o $(PROGRAM)

run: $(test)
	./$(PROGRAM)

COV_FILES = $(wildcard *.gcda) $(wildcard *.gcno) $(wildcard *.gcov)

.PHONY: clean
clean:
	rm -f $(PROGRAM) $(wildcard *.o) $(COV_FILES)

#$ gcc -c reverse.c -Wall -Wextra -Werror -std=c11 -fprofile-arcs -ftest-coverage
#$ gcc -c reverse_test.c -Wall -Wextra -Werror -std=c11
#$ gcc -o reverse_test reverse.o reverse_test.o -fprofile-arcs
