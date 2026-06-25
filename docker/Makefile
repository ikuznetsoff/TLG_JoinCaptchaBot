
SHELL = /bin/bash
NAME = captcha-bot
DOCKERFILE = docker/Dockerfile
# Build context is the repository root (one level up from this file),
# so the image is built from the local source tree.
CONTEXT = ..

.PHONY: build force test debug

build:
	docker build -f "${DOCKERFILE}" -t "${NAME}" ${CONTEXT}

force:
	docker build -f "${DOCKERFILE}" -t "${NAME}" --no-cache ${CONTEXT}

test:
	$(MAKE) build
	docker run -it --rm $(NAME):latest

debug:	build
	docker run -it --rm --user=root --entrypoint ${SHELL} $(NAME):latest
