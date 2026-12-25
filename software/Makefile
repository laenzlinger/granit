.DEFAULT_GOAL := help
.PHONY: help build provision clean

PIGEN_DIR := pi-gen-upstream
PIGEN_REPO := https://github.com/RPi-Distro/pi-gen.git
PIGEN_COMMIT := ef670ac8d460d683c25cebdfededcdf782d7ae92
PIGEN_STAMP := $(PIGEN_DIR)/.git/granit-$(PIGEN_COMMIT)
PI_HOST ?= granit.local

# Stamp is named after the commit, so changing the pin triggers a new checkout
$(PIGEN_STAMP):
	git init -q $(PIGEN_DIR)
	git -C $(PIGEN_DIR) fetch -q --depth 1 $(PIGEN_REPO) $(PIGEN_COMMIT)
	git -C $(PIGEN_DIR) checkout -q -f --detach $(PIGEN_COMMIT)
	rm -f $(PIGEN_DIR)/.git/granit-*
	touch $@

build: $(PIGEN_STAMP) ## Build Granit OS image (Docker)
	cp pi-gen/config $(PIGEN_DIR)/config
	cp -r pi-gen/stage-granit $(PIGEN_DIR)/
	# Export only the granit image, not the plain Lite image from stage2
	touch $(PIGEN_DIR)/stage2/SKIP_IMAGES
	chmod +x $(PIGEN_DIR)/stage-granit/*/00-run.sh 2>/dev/null || true
	cd $(PIGEN_DIR) && ./build-docker.sh

provision: ## Provision Granit device via Ansible (PI_HOST=x.x.x.x)
	cd ansible && ansible-playbook -i inventory/hosts.ini playbook.yml

clean: ## Remove build artifacts
	docker rm -v pigen_work 2>/dev/null || true
	rm -rf $(PIGEN_DIR)

help:
	@grep -E '^[a-zA-Z_-]+:.*?## .*$$' $(MAKEFILE_LIST) | sort | awk 'BEGIN {FS = ":.*?## "}; {printf "\033[36m%-20s\033[0m %s\n", $$1, $$2}'
