ifeq ($(shell awk 'BEGIN{srand(); printf("%d", 2*rand())}'), 0)
RANDOM_COLOUR := red
else
RANDOM_COLOUR := blue
endif

.PHONY: run

run:
	@echo "$(RANDOM_COLOUR)"
