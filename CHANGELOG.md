# Changelog

All notable changes to this project will be documented in this file.

Please choose versions by [Semantic Versioning](http://semver.org/).

* MAJOR version when you make incompatible API changes,
* MINOR version when you add functionality in a backwards-compatible manner, and
* PATCH version when you make backwards-compatible bug fixes.

## Unreleased

- chore: update github.com/bborbe/errors to v1.7.5, github.com/bborbe/http to v1.29.3, github.com/bborbe/kafka to v1.31.0, github.com/bborbe/log to v1.7.13, github.com/bborbe/run to v1.13.3, github.com/bborbe/sentry to v1.11.5, github.com/bborbe/service to v1.12.5, github.com/bborbe/time to v1.27.33, github.com/onsi/ginkgo/v2 to v2.41.1, github.com/onsi/gomega to v1.47.7

## v1.10.4

- chore: delete the dead vendored `hack/build-job.yaml` (the cluster build fetches `build-job.yaml` from `bborbe/coding/master/hack`), and correct the `Makefile.docker` comment that still named the vendored path.

## v1.10.3

- chore: update go module dependencies

## v1.10.2

- chore: update Go to 1.27.5 and github.com/bborbe/errors to v1.7.2, github.com/bborbe/http to v1.29.0, github.com/bborbe/kafka to v1.30.5, github.com/bborbe/log to v1.7.11, github.com/bborbe/run to v1.13.1, github.com/bborbe/sentry to v1.11.2, github.com/bborbe/service to v1.12.3, github.com/bborbe/time to v1.27.31, github.com/onsi/ginkgo/v2 to v2.36.0, github.com/onsi/gomega to v1.45.0

## v1.10.1

- chore: update github.com/IBM/sarama to v1.62.0, github.com/bborbe/errors to v1.7.1, github.com/bborbe/http to v1.28.2, github.com/bborbe/kafka to v1.30.4, github.com/bborbe/log to v1.7.10, github.com/bborbe/run to v1.13.0, github.com/bborbe/sentry to v1.11.1, github.com/bborbe/service to v1.12.2, github.com/bborbe/time to v1.27.30, github.com/onsi/ginkgo/v2 to v2.35.0

## v1.10.0

- feat: consume the shared cluster build script instead of a vendored copy — `hack/build-cluster.sh` is gone and `Makefile.docker` fetches `build-cluster.sh` and `build-job.yaml` from `bborbe/coding` into `.build-scripts/` at build time, so a change to the build path is one PR there instead of one PR in every repo. `hack/cluster-alias.sh` stays vendored (the parse-time `BUILD_TARGET` probe sources it) and is copied into the fetch dir, so the probe and the build cannot resolve different aliases. The recipe prints the fetched script's `sha256sum` so a build can be traced to the exact script revision that ran it, and `PUSH` is now a make variable (`PUSH=false make build …`); `BUILD_SCRIPTS_URL` and `BUILD_SCRIPTS_DIR` join the `BUILD_VALUES` metacharacter guard. Task: 81f18fc5-f22f-45b5-8dd3-1d20675bed77

## v1.9.1

- chore: remove stale vulnerability ignore IDs that no longer apply (govulncheck, trivy)

## v1.9.0

- feat: add a `check-task-link` gate that fails a PR whose body carries no `Task: <task_identifier>` line, and install a pinned, checksum-verified Trivy release so `test` stops failing on the retired keyring helper

## v1.8.2

- chore: update github.com/bborbe/errors to v1.6.7, github.com/bborbe/http to v1.26.34, github.com/bborbe/kafka to v1.29.14, github.com/bborbe/log to v1.7.9, github.com/bborbe/run to v1.11.12, github.com/bborbe/sentry to v1.10.8, github.com/bborbe/service to v1.11.4, github.com/bborbe/time to v1.27.28

## v1.8.1

- chore: update Go to 1.27.4

## v1.8.0

- feat: `make build` resolves `BUILD_TARGET` from a bounded sun probe — sun when reachable, local docker as the fallback. An explicit `BUILD_TARGET` always wins, and the decision prints at parse time so it is visible under `make -n`

## v1.7.14

- chore: update github.com/bborbe/http to v1.26.33, github.com/bborbe/kafka to v1.29.12, github.com/bborbe/log to v1.7.8, github.com/bborbe/run to v1.11.10, github.com/bborbe/time to v1.27.26, github.com/onsi/ginkgo/v2 to v2.34.0

## v1.7.13

- chore: restate the do-not-merge contract in the gate workflow

## v1.7.12

- chore: update github.com/bborbe/errors to v1.6.6, github.com/bborbe/kafka to v1.29.11, github.com/bborbe/log to v1.7.6, github.com/bborbe/sentry to v1.10.7, github.com/bborbe/time to v1.27.25

## v1.7.11

- chore: update github.com/bborbe/kafka to v1.29.10, github.com/bborbe/run to v1.11.9, github.com/bborbe/time to v1.27.24

## v1.7.10

- chore: update go module dependencies

## v1.7.9

- chore: update github.com/bborbe/kafka to v1.29.8, github.com/bborbe/time to v1.27.22

## v1.7.8

- chore: update github.com/bborbe/run to v1.11.8

## v1.7.7

- chore: update github.com/bborbe/kafka to v1.29.6

## v1.7.6

- chore: update github.com/bborbe/kafka to v1.29.5

## v1.7.5

- chore: update github.com/bborbe/kafka to v1.29.4, github.com/bborbe/time to v1.27.21

## v1.7.4

- chore: update github.com/bborbe/run to v1.11.7

## v1.7.3

- chore: update go module dependencies

## v1.7.2

- chore: update github.com/bborbe/kafka to v1.29.3, github.com/bborbe/run to v1.11.6, github.com/bborbe/time to v1.27.20

## v1.7.1

- chore: update github.com/bborbe/http to v1.26.32, github.com/bborbe/kafka to v1.29.2, github.com/bborbe/service to v1.11.2, github.com/bborbe/time to v1.27.19

## v1.7.0

- feat: `BUILD_TARGET` selects where `make build` runs — `local` (the default) keeps the Docker daemon, any other value builds in that cluster as a Job from `hack/build-job.yaml`, so a release image no longer needs the Mac. `check-version-tag` applies to both arms: the image is tagged `$(VERSION)`, the newest tag repo-wide, so without it a remote build from an untagged tree would republish a released tag with unreleased code
- fix: the push secret is applied with `--server-side`, so client-side apply can no longer copy `.data.dockerconfigjson` into the `last-applied-configuration` annotation, where it outlived a rotation and was exported by tooling that redacts `.data` but not annotations. The build-value guard is also scoped to the build goals now, so a branch named `feat/a(b)` no longer aborts `make test`
- fix: the build refuses any value carrying a shell-active character, checked at make parse time so it covers every target. A git refname may legally contain `'`, `"`, `;`, `$` and backticks, and the shell re-expands `$(…)` even inside double quotes, so a branch or tag named `feat/x'; cmd; '` or `v1$(id)` would have run a command on the operator's host before `hack/build-cluster.sh`'s own whitelist was reached. A recipe-line guard ran too late — `check-version-tag`, `upload` and `clean` render the same values and would already have run
- fix: the single-quote guard covers both arms, not just the remote one. The local arm pastes `BRANCH` and `BUILD_TAG` into `docker build` unquoted, where a refname containing `;` alone was enough to run a command; its values are quoted now and the guard sits above the arm split. `check-version-tag` also refuses a `BUILD_REF` that resolves to a different commit than the tag it would push, so `BUILD_REF=main` from a tagged tree can no longer publish `main` as `vX.Y.Z`
- fix: a finished build Job is replaced rather than blocking the next build of the same tag. It keeps its name for `ttlSecondsAfterFinished` (24h), so the previous outright refusal made the retry after a failed build impossible without a manual `kubectl delete job`; a still-running Job is still refused. `TIMEOUT` now goes through the same newline-rejecting check as every other rendered value, and an ambient `SOURCE_DATE_EPOCH` that disagrees with the commit fails on the Mac instead of inside the cluster
- refactor: the docker targets move from `Makefile` into `Makefile.docker`, so the `BUILD_TARGET` switch sits next to the commands it guards

## v1.6.39

- chore: update github.com/bborbe/run to v1.11.5

## v1.6.38

- chore: update github.com/bborbe/errors to v1.6.5, github.com/bborbe/kafka to v1.29.1, github.com/bborbe/run to v1.11.4

## v1.6.37

- chore: update github.com/bborbe/errors to v1.6.4, github.com/bborbe/http to v1.26.31, github.com/bborbe/kafka to v1.29.0, github.com/bborbe/log to v1.7.5, github.com/bborbe/run to v1.11.3, github.com/bborbe/sentry to v1.10.6, github.com/bborbe/service to v1.11.1, github.com/bborbe/time to v1.27.18

## v1.6.36

- chore: update Go to 1.27.3 and github.com/bborbe/http to v1.26.30, github.com/bborbe/kafka to v1.28.4, github.com/bborbe/log to v1.7.4, github.com/bborbe/run to v1.11.2, github.com/bborbe/sentry to v1.10.5, github.com/bborbe/service to v1.11.0, github.com/bborbe/time to v1.27.17

## v1.6.35

- fix: bump `osv-scanner` to v2.6.0 so the Linux vulnerability gates stop failing. v2.3.1 pins `golang.org/x/tools` v0.38.0, whose SSA builder aborts with `unexpected expr: *ast.KeyValueExpr` on the promoted-field composite-literal key Go 1.27 permits in the Linux stdlib, so a repo on the old pin passes locally on darwin and fails only in Linux CI. Where `golang.org/x/net` is older than v0.60.0 it is raised to v0.60.0, clearing `GO-2026-6603/6610/6611/6612/6617`, which fail both `vulncheck` and `trivy`.
## v1.6.34

- chore: update github.com/bborbe/errors to v1.6.3, github.com/bborbe/log to v1.7.3, github.com/bborbe/sentry to v1.10.3, github.com/bborbe/time to v1.27.16, github.com/onsi/ginkgo/v2 to v2.33.1

## v1.6.33

- chore: update Go to 1.27.2 and github.com/IBM/sarama to v1.61.1, github.com/bborbe/kafka to v1.26.0, github.com/bborbe/log to v1.7.2, github.com/bborbe/run to v1.11.0, github.com/bborbe/sentry to v1.10.2, github.com/bborbe/service to v1.10.14, github.com/onsi/ginkgo/v2 to v2.33.0, github.com/onsi/gomega to v1.44.0, github.com/prometheus/client_golang to v1.25.0

## v1.6.32

- chore: update Go to 1.27.1 and github.com/bborbe/errors to v1.6.1, github.com/bborbe/http to v1.26.26, github.com/bborbe/kafka to v1.25.16, github.com/bborbe/run to v1.10.2, github.com/bborbe/sentry to v1.10.1, github.com/bborbe/service to v1.10.13, github.com/bborbe/time to v1.27.14, github.com/onsi/gomega to v1.43.0

## v1.6.31

- fix: `make build` refuses to stamp a version onto a tree that is not that version's tag (`check-version-tag`, escape hatch `ALLOW_UNTAGGED_BUILD=1`). `VERSION` defaults to the newest tag repo-wide, so an operator-run build from an untagged or older tree silently republishes under the newest tag. The guard compares `git describe --exact-match HEAD` against `$(VERSION)` and exits non-zero on mismatch.

## v1.6.30

- chore: update Go to 1.27.0 and github.com/IBM/sarama to v1.60.2, github.com/bborbe/errors to v1.5.21, github.com/bborbe/http to v1.26.25, github.com/bborbe/kafka to v1.25.9, github.com/bborbe/log to v1.6.25, github.com/bborbe/run to v1.9.37, github.com/bborbe/sentry to v1.9.27, github.com/bborbe/service to v1.10.10, github.com/bborbe/time to v1.27.11

## v1.6.29

- chore: Bump golangci-lint to v2.13.1 and errcheck to v1.20.0 for Go 1.27 toolchain compatibility
- chore: Run gofmt last in the format target so golines wrapping is normalized before the gofmt lint check

## v1.6.28

- update Go to 1.26.6 and update dependencies
- fix GO-2026-6179, GO-2026-6180, CVE-2026-56864, CVE-2026-56865 (golang.org/x/mod)

## v1.6.27

- update Go to 1.26.6 and update dependencies
- fix GO-2026-5841 (klauspost/compress OOB read)
- fix GO-2026-6179, GO-2026-6180, CVE-2026-56864, CVE-2026-56865 (golang.org/x/mod)

## v1.6.26

- Bump `golang.org/x/text` to v0.39.0 (CVE-2026-56852)

## v1.6.25

- bump bborbe deps (errors, http, kafka, log, run, sentry, service, time, etc.)
- bump go toolchain to 1.26.5 (CI + Dockerfile)
- exclude no-fix advisory GO-2026-5932 (x/crypto/openpgp unmaintained)

## v1.6.24

- bump github.com/IBM/sarama v1.50.2 → v1.50.3
- bump github.com/bborbe/kafka v1.23.2 → v1.25.0
- bump golang.org/x/* packages
- bump ginkgo/gomega and sentry-go

## v1.6.23

- bump alpine 3.23 → 3.24
- bump IBM/sarama v1.50.1 → v1.50.2
- bump bborbe/kafka v1.23.1 → v1.23.2
- bump ginkgo/v2 v2.29.0 → v2.31.0, gomega v1.41.0 → v1.42.0
- bump pierrec/lz4/v4 v4.1.26 → v4.1.27, drop go-errors/errors

## v1.6.22

- bump Go 1.26.3 → 1.26.4 in Dockerfile and go.mod
- update IBM/sarama v1.49.0 → v1.50.1 and all bborbe/* deps
- drop standalone errcheck/gosec targets; move config into .golangci.yml
- add .maintainer.yaml for autoRelease + autoApprove
- add cloud.google.com/go v0.26.0 exclude to go.mod

## v1.6.21

- Update dependencies (IBM/sarama v1.49.0, bborbe/service v1.10.0, bborbe/time v1.27.0)
- Update golang.org/x/crypto, x/net, x/sys, x/text to latest
- Improve vulncheck with configurable ignore list (VULNCHECK_IGNORE)
- Add fix target for bulk dependency updates

## v1.6.20

- Bump Go toolchain to 1.26.3
- Update IBM/sarama v1.47.0 → v1.48.0
- Update bborbe/* dependencies (errors, log, run, sentry, service, time, collection)
- Update getsentry/sentry-go v0.46.1 → v0.46.2

## v1.6.19

- chore: Migrate to tools.env + Makefile @version pattern; remove tools.go and obsolete replace block. go.mod reduced from 467 to 65 lines.
- chore: Bump bborbe/* direct deps to latest (errors v1.5.12, http v1.26.11, kafka v1.22.12, log v1.6.12, run v1.9.23, sentry v1.9.16, service v1.9.10, time v1.25.10)
- chore: Remove all stale CVE suppressions (docker, bbolt, bleve, pgx, aws-sdk all removed with tools.go)
- chore: Simplify vulncheck jq filter (no active findings remain after dep cleanup)

## v1.6.17

- Update bborbe/* dependencies (errors, http, kafka, log, run, sentry, service, time)
- Update golang.org/x/* packages (crypto, mod, net, tools, text, vuln)
- Update getsentry/sentry-go to v0.45.0 and go-git to v5.18.0

## v1.6.16

- Update Go from 1.26.1 to 1.26.2
- Update bborbe/* dependencies (errors, http, kafka, log, run, sentry, service, time)
- Update third-party deps (klauspost/compress, moby/buildkit, golang.org/x/sys, docker/cli)
- Add CVE ignores for bbolt, bleve, pgx, aws-sdk-go-v2

## v1.6.15

- Update go-git/go-git to v5.17.1 (fix security vulnerabilities)

## v1.6.14

- Update bborbe/* dependencies (errors, http, kafka, log, run, sentry, service, time)
- Update golangci-lint to v2.11.4, gosec to v2.25.0, osv-scanner to v2.3.5
- Update docker, containerd, opentelemetry, and other indirect dependencies
- Add opencontainers/runtime-spec replace directive for compatibility

## v1.6.13

- chore: verify project health — all tests, linting, and precommit checks pass

## v1.6.12

- chore: verify project health — all tests, linting, and precommit checks pass

## v1.6.11

- Update bborbe/errors to v1.5.4
- Update bborbe/run to v1.9.5
- Update bborbe/time to v1.25.0
- Update docker/cli to v29.3.0 and go.yaml.in/yaml/v3 to v3.0.4
- Remove replace/exclude directives from go.mod

## v1.6.10

- go mod update

## v1.6.9

- go mod update

## v1.6.8

- Update github.com/bborbe/errors v1.5.1 → v1.5.2
- Update github.com/bborbe/log v1.6.1 → v1.6.2
- Update github.com/bborbe/sentry v1.9.4 → v1.9.6
- Update github.com/bborbe/time v1.21.1 → v1.22.0

## v1.6.7

- Update GitHub workflows to v1 plugin system
- Simplify Claude Code action with inline conditions
- Add ready_for_review and reopened triggers

## v1.6.6

- Update github.com/bborbe/sentry v1.9.2 → v1.9.4
- Update github.com/onsi/ginkgo/v2 v2.27.5 → v2.28.1
- Update github.com/onsi/gomega v1.39.0 → v1.39.1
- Update golang.org/x dependencies (mod, net, tools, telemetry)

## v1.6.5

- update bborbe/argument to v2.12.3
- update bborbe/kv to v1.18.1
- update bborbe/math to v1.3.1
- update bborbe/parse to v1.10.1
- update bborbe/validation to v1.4.1

## v1.6.4

- improve Docker build with BuildKit and build args for git version, commit, and date
- add BUILD_GIT_COMMIT and BUILD_DATE environment variables to Dockerfile
- refactor Makefile to use VERSION from git tags
- add check-go-mod target to automate vendor updates
- improve Docker cleanup with builder prune and max-used-space limit
- rename REGISTRY to DOCKER_REGISTRY for clarity

## v1.6.3

- refactor build metrics from global state to dependency injection
- add configurable Prometheus namespace via PROMETHEUS_NAMESPACE
- move build-info-metrics.go from metrics package to pkg package

## v1.6.2

- update golang to 1.25.6
- update alpine to 3.23
- update bborbe/* dependencies to latest
- update IBM/sarama to v1.46.3
- update getsentry/sentry-go to v0.40.0

## v1.6.1

- add .PHONY declarations to all Makefile targets
- add go-modtool for go.mod formatting in format target
- add mocks directory creation in generate target
- update dependencies to latest versions

## v1.6.0

- enhance golangci-lint configuration with comprehensive linter settings (funlen, gocognit, nestif, maintidx)
- add readability and style linters (gofmt, goimports, errname, unparam)
- add safety linters (bodyclose, forcetypeassert, asasalint, prealloc)
- refactor changes-provider.go to reduce cognitive complexity (32 → <20) with extracted helper methods
- refactor handler.go to reduce cognitive complexity (22 → <20) with extracted functions
- update containerd dependency to v1.7.29 (security fix for GHSA-m6hq-p25p-ffr2, GHSA-pwhc-rpq9-4c8w)
- update opencontainers/selinux to v1.13.0 (security fix for GHSA-cgrx-mc8f-2prm)
- improve code maintainability by extracting focused, single-responsibility functions
- update CI/CD workflow configuration
- update Dockerfile dependencies

## v1.5.0

- add configurable error preview content length via ERROR_PREVIEW_CONTENT_LENGTH environment variable
- add --error-preview-content-length flag to control error message preview size
- add support for unlimited preview length with -1 value
- add comprehensive tests for configurable preview length (10 bytes, unlimited, zero, larger than content)
- update converter to accept errorPreviewContentLength parameter
- update factory to pass preview length configuration through dependency chain
- maintain backward compatibility with default 100 bytes preview length

## v1.4.1

- improve JSON unmarshal error messages with structured format
- add security fix: limit error preview fields to 100 bytes to prevent DoS
- change error format from string to map with error, valueLength, previewBase64, previewHex
- add hex encoding for binary data preview (safe for non-UTF8 data)
- add comprehensive edge case tests (100 bytes boundary, truncation, binary data)
- add function documentation explaining error structure
- migrate to libhttp.SendJSONResponse with context support
- update dependencies (bborbe/http v1.16.0)
- improve code formatting and organization

## v1.4.0

- add golangci-lint configuration with comprehensive linter settings
- enhance Makefile with additional security checks (gosec, trivy, osv-scanner)
- add code formatting tools (golines for line length enforcement, gofmt)
- add license header automation to precommit workflow
- update build tooling dependencies in tools.go
- improve CI/CD workflow configuration
- refactor code organization and update dependencies
- disable race detection in tests for performance
- enhance error handling and code quality checks

## v1.3.2

- add input validation for filter parameter with maximum length check (1024 bytes)
- add comprehensive tests for filter parameter validation
- update API documentation to include filter parameter limits
- improve security by preventing potential DoS attacks via oversized filter parameters

## v1.3.1

- refactor MatchesFilter function to separate filter.go file with dedicated tests
- add pkg factory pattern for clean dependency injection and handler creation
- improve code organization by separating filtering logic from changes provider
- add comprehensive unit tests for factory pattern
- update main.go to use factory pattern for handler creation

## v1.3.0

- add binary filtering functionality to `/read` endpoint
- add optional `filter` query parameter for exact binary pattern matching
- filter performs case-sensitive substring search in raw Kafka message values
- split `pkg/changes.go` into separate files by type (`record.go` and `changes-provider.go`)
- add comprehensive tests for binary filtering functionality
- improve test coverage to 52.2%

## v1.2.0

- add tests for all important files

## v1.1.0

- remove vendor
- add github workflow
- go mod update

## v1.0.1

- improve unparseable json output

## v1.0.0

- Initial Version
