C=gcc
CFLAGS=-c -Wall -Werror -Wextra -ggdb
LDFLAGS=
SOURCES=cat.c cat_lib.c
OBJECTS=$(SOURCES:.c=.o)
EXECUTABLE=cat
TEST_SOURSES=tests.sh

all: test

test: cat $(TEST_SOURCES)
	bash tests.sh

#cat.a: $(SOURCES)
#	$(CC) $(CFLAGS) -c $(SOURCES)
#	ar cr cat.a *.o

#cat
cat: $(OBJECTS)
	$(C) $(LDFLAGS) $(OBJECTS) -o $(EXECUTABLE)

rebuild:
	make cleanall
	make

.c.o: $(CC) $(CFLAGS) $< -o $@

cleanall:
	rm -rf $(OBJECTS) $(EXECUTABLE)

