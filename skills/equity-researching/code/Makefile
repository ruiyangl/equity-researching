.DEFAULT_GOAL := all

# Run from this directory (skills/equity-researching/code/), which holds pyproject.toml and uv.lock.
VALUATION := valuation
CHECK_COMPLEXITY := check_complexity.py

# The revision `make complexity` compares the working tree with, e.g. `make complexity BASE=main`.
BASE ?= HEAD

# [study] to target a command instead of file in the Makefile, use .PHONY
# [study] the "." infront of 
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

.PHONY: test
test: .uv ## Run the dcf.py tests
	cd $(VALUATION) && uv run --no-project --with pytest python -B -m pytest tests

.PHONY: all
all: lint complexity test ## Run ruff, the complexity check and the tests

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
