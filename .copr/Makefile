# COPR Makefile for automated tailscale-derp (derper) builds
# Builds the Tailscale release pinned in versions.json

# COPR provides outdir, set default for local testing
outdir ?= .

# Everything is resolved from this file's location, not the working
# directory: COPR and local runs call make from different places.
COPR_DIR := $(patsubst %/,%,$(dir $(abspath $(lastword $(MAKEFILE_LIST)))))
REPO_DIR := $(patsubst %/,%,$(dir $(COPR_DIR)))

# check_versions.sh polls the same repo; keep TAILSCALE_REPO there in step.
TAILSCALE_REPO ?= https://github.com/tailscale/tailscale.git

# Pinned by check_versions.sh. Override on the command line to test another
# release: make srpm VERSION=1.106.6 COMMIT=<full sha of its tag's commit>
VERSION ?= $(shell sed -n 's/.*"version": *"\([^"]*\)".*/\1/p' $(REPO_DIR)/versions.json | head -1)
COMMIT ?= $(shell sed -n 's/.*"commit": *"\([^"]*\)".*/\1/p' $(REPO_DIR)/versions.json | head -1)

COPR_USER ?= reversejames
COPR_PROJECT ?= tailscale-derp
PACKAGE := tailscale-derp

# Default target for COPR
srpm:
	@echo "=== Starting $(PACKAGE) SRPM build ==="
	@echo "Output directory: $(outdir)"
	@echo "Working directory: $(COPR_DIR)"
	@echo "User: $$(whoami)"

	@if [ -z "$(VERSION)" ] || [ -z "$(COMMIT)" ]; then \
		echo "ERROR: could not read version and commit from $(REPO_DIR)/versions.json"; \
		exit 1; \
	fi
	@echo "Building tailscale $(VERSION) at commit $(COMMIT)"

	# Install git if not available
	@if ! command -v git >/dev/null 2>&1; then \
		echo "=== Git not found, installing it ==="; \
		if command -v dnf >/dev/null 2>&1; then \
			echo "Using DNF to install git..."; \
			dnf install -y git || (echo "ERROR: Failed to install git with dnf" && exit 1); \
		elif command -v yum >/dev/null 2>&1; then \
			echo "Using YUM to install git..."; \
			yum install -y git || (echo "ERROR: Failed to install git with yum" && exit 1); \
		else \
			echo "ERROR: No package manager found to install git"; \
			exit 1; \
		fi; \
		echo "Git installed successfully"; \
	else \
		echo "=== Git is already available ==="; \
	fi

	# Verify git is now available
	@which git || (echo "ERROR: git still not found after installation attempt" && exit 1)

	@cd "$(COPR_DIR)" || exit 1; \
	echo "=== Cloning tailscale v$(VERSION) from $(TAILSCALE_REPO) ==="; \
	rm -rf tailscale-src; \
	git -c advice.detachedHead=false clone --quiet --depth=1 --branch "v$(VERSION)" $(TAILSCALE_REPO) tailscale-src || exit 1; \
	\
	echo "=== Verifying the tag still points at the pinned commit ==="; \
	HEAD_COMMIT=$$(git -C tailscale-src rev-parse HEAD) || exit 1; \
	if [ "$$HEAD_COMMIT" != "$(COMMIT)" ]; then \
		echo "ERROR: v$(VERSION) is $$HEAD_COMMIT upstream but versions.json pins $(COMMIT)"; \
		echo "Run check_versions.sh --update to pick up the retag, or check why it moved"; \
		exit 1; \
	fi; \
	\
	echo "=== Creating source tarball ==="; \
	git -C tailscale-src archive --format=tar.gz --prefix="tailscale-$(VERSION)/" \
		-o "$(COPR_DIR)/tailscale-$(VERSION).tar.gz" HEAD || exit 1; \
	rm -rf tailscale-src; \
	\
	echo "=== Determining release number ==="; \
	FEDORA_VER=$$(rpm -E %fedora 2>/dev/null || echo "42"); \
	echo "Checking COPR for existing builds of version $(VERSION) on Fedora $$FEDORA_VER"; \
	COPR_URL="https://download.copr.fedorainfracloud.org/results/$(COPR_USER)/$(COPR_PROJECT)/fedora-$$FEDORA_VER-x86_64"; \
	BUILD_DIRS=$$(curl -s "$$COPR_URL/" 2>/dev/null | grep -oE '[0-9]+-$(PACKAGE)' | head -10); \
	EXISTING_RELEASES=""; \
	for dir in $$BUILD_DIRS; do \
		RPMS=$$(curl -s "$$COPR_URL/$$dir/" 2>/dev/null | grep -oE "$(PACKAGE)-$(VERSION)-[0-9]+\.fc[0-9]+\.x86_64\.rpm" | head -1); \
		if [ -n "$$RPMS" ]; then \
			REL=$$(echo "$$RPMS" | sed "s/.*-\([0-9]\+\)\.fc[0-9]\+\.x86_64\.rpm/\1/"); \
			EXISTING_RELEASES="$$EXISTING_RELEASES $$REL"; \
		fi; \
	done; \
	if [ -n "$$EXISTING_RELEASES" ]; then \
		MAX_REL=$$(echo $$EXISTING_RELEASES | tr ' ' '\n' | sort -n | tail -1); \
		RELEASE_NUM=$$(($$MAX_REL + 1)); \
		echo "Found existing release $$MAX_REL, incrementing to $$RELEASE_NUM"; \
	else \
		RELEASE_NUM=1; \
		echo "No existing builds found for $(VERSION), starting with release 1"; \
	fi; \
	\
	echo "=== Generating spec file ==="; \
	SHORT_COMMIT=$$(echo "$(COMMIT)" | cut -c1-9); \
	sed -e "s|@VERSION@|$(VERSION)|g" \
		-e "s|@RELEASE@|$$RELEASE_NUM|g" \
		-e "s|@COMMIT@|$(COMMIT)|g" \
		-e "s|@SHORTCOMMIT@|$$SHORT_COMMIT|g" \
		-e "s|@CHANGELOG_DATE@|$$(LC_ALL=C date '+%a %b %d %Y')|g" \
		$(PACKAGE).spec.in > $(PACKAGE).spec || exit 1; \
	if grep -n '@[A-Z_]*@' $(PACKAGE).spec; then \
		echo "ERROR: unsubstituted placeholders left in $(PACKAGE).spec"; \
		exit 1; \
	fi; \
	echo "Spec file generated"; \
	\
	echo "=== Verifying generated files ==="; \
	ls -la tailscale-$(VERSION).tar.gz derper.service derper.sysconfig $(PACKAGE).spec || exit 1; \
	\
	echo "=== Building SRPM ==="; \
	rpmbuild -bs \
		--define "_sourcedir $(COPR_DIR)" \
		--define "_specdir $(COPR_DIR)" \
		--define "_builddir $(COPR_DIR)" \
		--define "_srcrpmdir $(abspath $(outdir))" \
		--define "_rpmdir $(COPR_DIR)" \
		$(PACKAGE).spec || exit 1; \
	\
	echo "=== SRPM build complete ==="; \
	ls -la $(abspath $(outdir))/*.src.rpm

clean:
	@cd "$(COPR_DIR)" && rm -f *.tar.gz $(PACKAGE).spec *.src.rpm *.rpm
	@rm -rf "$(COPR_DIR)/tailscale-src"

.PHONY: srpm clean
