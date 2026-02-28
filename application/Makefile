DOCKER_COMPOSE = docker compose --project-directory .. -f ../docker-compose.yml

up:
	$(DOCKER_COMPOSE) down && $(DOCKER_COMPOSE) up -d

down:
	$(DOCKER_COMPOSE) down

build:
	$(DOCKER_COMPOSE) build

restart:
	$(DOCKER_COMPOSE) restart

ps:
	$(DOCKER_COMPOSE) ps

bash:
	$(DOCKER_COMPOSE) exec app bash

migrate:
	$(DOCKER_COMPOSE) exec app php artisan migrate

test:
	$(DOCKER_COMPOSE) exec app php artisan test

tinker:
	$(DOCKER_COMPOSE) exec app php artisan tinker

install:
	$(DOCKER_COMPOSE) exec app composer install
	$(DOCKER_COMPOSE) exec app npm install
	$(DOCKER_COMPOSE) exec app npm run build

# Helper to fix permissions if needed
permissions:
	sudo chown -R $(USER):$(USER) .
	chmod -R 775 storage bootstrap/cache
