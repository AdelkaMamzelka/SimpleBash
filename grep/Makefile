CC=gcc
CFLAGS=-c -Wall -Werror -Wextra -ggdb
LDFLAGS=
SOURCES=grep.c grep_lib.c
OBJECTS=$(SOURCES:.c=.o)
EXECUTABLE=grep
TEST_SOURSES=tests_grep.sh

all: test

test: grep $(TEST_SOURCES)
	bash tests_grep.sh
	
#grep
grep: $(OBJECTS)
	$(CC) $(LDFLAGS) $(OBJECTS) -o $(EXECUTABLE)

rebuild:
	make cleanall
	make

.c.o: $(CC) $(CFLAGS) $< -o $@

cleanall:
	rm -rf $(OBJECTS) $(EXECUTABLE)
