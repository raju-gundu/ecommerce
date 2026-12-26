COMPOSE := docker compose
APP_SERVICE := user-service

ifeq ($(OS),Windows_NT)
MVN := .\mvnw.cmd
else
MVN := ./mvnw
endif

.DEFAULT_GOAL := help

.PHONY: help up build down down-v stop-app restart-app ps logs run test

help: ## Show available commands
	@echo "  make up           Build and start all containers"
	@echo "  make build        Rebuild user-service image"
	@echo "  make down         Stop and remove containers (keeps MySQL data)"
	@echo "  make down-v       Stop and remove containers and wipe MySQL data"
	@echo "  make stop-app     Stop only user-service (frees port 8181)"
	@echo "  make restart-app  Rebuild and restart only user-service"
	@echo "  make ps           Show container status"
	@echo "  make logs         Follow user-service logs"
	@echo "  make run          Run locally via Maven"
	@echo "  make test         Run tests"

up: ## Build and start all containers
	$(COMPOSE) up --build -d

build: ## Rebuild user-service image
	$(COMPOSE) build $(APP_SERVICE)

down: ## Stop and remove containers (keeps MySQL data)
	$(COMPOSE) down

down-v: ## Stop and remove containers and wipe MySQL data
	$(COMPOSE) down -v

stop-app: ## Stop only user-service (frees port 8181)
	$(COMPOSE) stop $(APP_SERVICE)

restart-app: ## Rebuild and restart only user-service
	$(COMPOSE) up --build -d $(APP_SERVICE)

ps: ## Show container status
	$(COMPOSE) ps

logs: ## Follow user-service logs
	$(COMPOSE) logs -f $(APP_SERVICE)

run: ## Run locally via Maven
	$(MVN) spring-boot:run

test: ## Run tests
	$(MVN) test
