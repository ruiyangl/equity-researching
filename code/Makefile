.DEFAULT_GOAL := all

# Run from this directory (code/ at the top of the repository), which holds pyproject.toml and uv.lock.
CHECK_COMPLEXITY := check_complexity.py

# The revision `make complexity` and `make test` compare the working tree with, e.g. `make test BASE=main`.
BASE ?= HEAD

# A module is a folder here with a tests/ folder: valuation, later market-sentiment, ...
# Modules never import each other; code more than one module uses lives in lib/.
MODULES := $(patsubst %/tests/,%,$(wildcard */tests/))

# What every module may depend on: a change to one of these tests every module.
SHARED := lib pyproject.toml uv.lock Makefile

# The top-level files and folders changed since BASE, untracked files included.
CHANGED := $(sort $(foreach file, \
	$(shell git diff --name-only --relative $(BASE)) $(shell git ls-files --others --exclude-standard), \
	$(firstword $(subst /, ,$(file)))))

# The modules to test: every one if something shared changed, else the changed ones.
AFFECTED := $(if $(filter $(SHARED),$(CHANGED)),$(MODULES),$(filter $(MODULES),$(CHANGED)))
MODULE ?= $(AFFECTED)

# [study] to target a command instead of file in the Makefile, use .PHONY
# [study] the "." in front of a name means make never picks the target as the default goal (the one plain `make`
#         runs); by convention it marks a helper that other targets depend on, not one you run yourself
# [study] study notes go above a target, never in its recipe: a tab-indented line is a shell command, so make
#         prints a `#` comment there before running it
# [study] each recipe line runs in its own new shell
# [study] @ stops make from printing the command line before running it; the command still runs and its output
#         still reaches the terminal
.PHONY: .uv
.uv: ## Check that uv is installed
	@uv --version || echo 'Please install uv: https://docs.astral.sh/uv/getting-started/installation/'

.PHONY: install
install: .uv ## Install the lint tools (complexipy, ruff) from uv.lock
	uv sync --frozen --group lint

.PHONY: sync
sync: .uv ## Update the lint tools and uv.lock
	uv sync --group lint

.PHONY: lint
lint: .uv ## Lint the code with ruff ([tool.ruff] in pyproject.toml)
	uv run --group lint ruff check

.PHONY: complexity
complexity: .uv ## Check the cognitive complexity of everything changed since BASE (default HEAD), untracked files included
	uv run --group lint $(CHECK_COMPLEXITY) --base $(BASE)

.PHONY: complexity-staged
complexity-staged: .uv ## Check the cognitive complexity of what is staged, before committing
	uv run --group lint $(CHECK_COMPLEXITY) --staged

# [study] if a recipe line fails, make stops and the lines after it don't run
# [study] make expands $(if ...) before the shell sees the line, so the shell only gets one of the two echos, and
#         echo never fails; with no changed module MODULE is empty and the for loop has nothing to loop over
.PHONY: test
test: .uv ## Test the modules changed since BASE (all if a shared file changed); MODULE=valuation picks one
	@$(if $(strip $(MODULE)),echo 'testing: $(MODULE)',echo 'no module changed since $(BASE): nothing to test')
	@for module in $(MODULE); do \
		(cd $$module && uv run --no-project --with pytest python -B -m pytest tests) || exit 1; \
	done

.PHONY: test-all
test-all: ## Test every module
	@$(MAKE) --no-print-directory test MODULE="$(MODULES)"

.PHONY: all
all: lint complexity test ## Run ruff, the complexity check and the tests of the changed modules

# [study] git runs hooks from .git/hooks; copying them (not linking) means switching branches never changes a hook
.PHONY: hooks
hooks: ## Install the git hooks: pre-commit (lint, complexity-staged) and pre-push (all, against origin/main)
	cp git-hooks/pre-commit git-hooks/pre-push "$$(git rev-parse --git-path hooks)/"

.PHONY: help
help: ## Show this help (usage: make help)
	@echo "Usage: make [recipe]"
	@echo "Recipes:"
	@awk '/^[a-zA-Z0-9_-]+:.*?##/ { \
		helpMessage = match($$0, /## (.*)/); \
		if (helpMessage) { \
			recipe = $$1; \
			sub(/:/, "", recipe); \
			printf "  \033[36m%-20s\033[0m %s\n", recipe, substr($$0, RSTART + 3, RLENGTH); \
		} \
	}' $(MAKEFILE_LIST)
