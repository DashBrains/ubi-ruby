# Project rules

## Image structure and build arguments

- `Dockerfile` builds Ruby from source on Red Hat UBI across three stages (`dependencies`, `builder`, `final`) using `yum --disableplugin=subscription-manager` and `ruby-install`.
- Default build arguments in `Dockerfile` are `IMAGE=ubi9` (used as `FROM redhat/${IMAGE}`), `RUBY_INSTALL_VERSION=0.10.1`, and `RUBY_BERSION=3.4.4`.
- The Ruby version build argument is spelled `RUBY_BERSION` in both `Dockerfile` and `.circleci/config.yml`. Update both files together if you rename it.
- Keep `yum clean all` and `ruby-install` uninstall and tarball cleanup intact so build tools and tarballs are removed from the final container filesystem (the `final` stage inherits `builder` layers, so later `RUN` steps do not shrink earlier layers).
- Preserve the `org.opencontainers.image.source` label pointing to `https://github.com/dashbrains/ubi-ruby`.

## Local build and validation

`.circleci/config.yml` has no pre-merge image build, so validate image-affecting changes locally.

- For image-affecting changes, build the affected `linux/amd64` variant locally without pushing, passing its `IMAGE` and `RUBY_BERSION` build args and a fresh local tag (for example, `docker buildx build --platform linux/amd64 --build-arg IMAGE=<ubi> --build-arg RUBY_BERSION=<ruby> --load --tag ubi-ruby-local:<ruby>-<ubi> .`).
- Only after a successful local build, verify the installed Ruby runtime with `docker run --rm --pull=never ubi-ruby-local:<ruby>-<ubi> ruby -v`.

## Publish path

- `.circleci/config.yml` defines the `build_and_publish` CircleCI workflow with a `main` branch filter and no pre-merge image build. Every merge to `main` (including guidance-only changes) builds and pushes images to Docker Hub in the same command, so merges to `main` need the owner's explicit approval.
- The workflow builds and pushes `linux/amd64` images for `ruby_version` (`3.4.4`, `3.3.8`, `3.2.8`) across `container_base` (`ubi9`, `ubi8`) to Docker Hub as `dashbrains/ubi-ruby:<ruby_version>-<container_base>`.
- CircleCI authenticates to Docker Hub using the `DOCKER_USERNAME` and `DOCKER_TOKEN` environment variables.
- CircleCI passes both `IMAGE` and `RUBY_BERSION` for every matrix entry. Update the matrix in `.circleci/config.yml` when published variants change, and update the defaults in `Dockerfile` (lines 1-28) when the default local target changes; these are separate choices.
