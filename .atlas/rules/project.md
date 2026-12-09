# Project rules

## Image structure and build arguments

- `Dockerfile` builds Ruby from source on Red Hat UBI across three stages (`dependencies`, `builder`, `final`) using `yum --disableplugin=subscription-manager` and `ruby-install`.
- Default build arguments in `Dockerfile` are `IMAGE=ubi9` (used as `FROM redhat/${IMAGE}`), `RUBY_INSTALL_VERSION=0.10.1`, and `RUBY_BERSION=3.4.4`.
- The Ruby version build argument is spelled `RUBY_BERSION` in both `Dockerfile` and `.circleci/config.yml`. Update both files together if you rename it.
- Keep `yum clean all` and `ruby-install` uninstall and tarball cleanup intact so build artifacts stay out of the final layer.
- Preserve the `org.opencontainers.image.source` label pointing to `https://github.com/dashbrains/ubi-ruby`.

## Local build and validation

Build and verify one target variant locally. CI builds the full matrix on `main`.

- Build a single `linux/amd64` variant locally without pushing by running `docker buildx build --platform linux/amd64 --build-arg IMAGE=ubi9 --build-arg RUBY_BERSION=3.4.4 --load --tag dashbrains/ubi-ruby:3.4.4-ubi9 .`.
- Verify the installed Ruby runtime in the built image with `docker run --rm dashbrains/ubi-ruby:3.4.4-ubi9 ruby -v`.

## Publish path

- `.circleci/config.yml` defines the `build_and_publish` CircleCI workflow, which runs only on pushes to `main`.
- The workflow builds and pushes `linux/amd64` images for `ruby_version` (`3.4.4`, `3.3.8`, `3.2.8`) across `container_base` (`ubi9`, `ubi8`) to Docker Hub as `dashbrains/ubi-ruby:<ruby_version>-<container_base>`.
- CircleCI authenticates to Docker Hub using the `DOCKER_USERNAME` and `DOCKER_TOKEN` environment variables.
- When updating supported Ruby or UBI versions, update the matrix in `.circleci/config.yml` and the default `ARG` values in `Dockerfile` together.
