# Changelog

All notable changes per release. Versions follow [semver](https://semver.org).

## v0.2.0, 2026-12-12

- Breaking: `ImageUrl.Detail` is now `*ImageUrlDetail` instead of `*string`. The new `ImageUrlDetail` type has the constants `ImageUrlDetailAuto`, `ImageUrlDetailHigh`, `ImageUrlDetailLow`, `ImageUrlDetailMedium` and `ImageUrlDetailOriginal`, plus a `Valid` method.
- Breaking: `ToolMessageRequestContent1` is now `[]ToolMessageRequest_Content_1_Item` instead of `[]TextContent`. The new `ToolMessageRequest_Content_1_Item` union type has `AsTextContent`, `FromTextContent` and `MergeTextContent`. Callers of `FromToolMessageRequestContent1`, `MergeToolMessageRequestContent1` and `AsToolMessageRequestContent1` must wrap their text parts in the new item type.
- Breaking: removed `Usage.ImageTokens`. Image token counts are now in `PromptTokensDetails.ImageTokens`.
- Added `ReasoningEffortMinimal`, `ReasoningEffortXhigh` and `ReasoningEffortMax` to the `ReasoningEffort` values. The `ChatCompletionRequest.ReasoningEffort` documentation notes that a model may reject values it does not support.
- Raised the minimum Go version in `go.mod` from 1.26.10 to 1.26.12 and moved the development image to `golang:1.26.12-trixie`. This fixes four `net/http` vulnerabilities found by govulncheck: GO-2026-7052, GO-2026-7051, GO-2026-7049 and GO-2026-6859.

## v0.1.4, 2026-10-28

- Updated Semgrep in the development image to 1.182.1 and refreshed its locked dependencies. certifi 2026.10.23 drops the emSign root CAs whose intermediate keys were compromised (GHSA-6q48-6c7w-9gw2).
- Dependabot no longer opens pull requests for `mcp` or the OpenTelemetry packages in `requirements-semgrep.txt`. Semgrep pins their versions itself, so bumping one of them on its own cannot install.
- Updated kin-openapi, which the code generator uses, from 0.142.0 to 0.149.0. The newer version fixes several panics on malformed specs reported in GitHub security advisories.
- The security scan merges its two gitleaks runs into one SARIF run. GitHub code scanning rejects a report with two runs from the same tool, so no scan results had been uploaded.

## v0.1.3, 2026-10-27

- The development image is based on Debian (`golang:1.26.10-trixie`) instead of Alpine. Alpine keeps only the latest build of each package, so the exact pins broke the image build whenever a package was updated. System packages now come from the snapshot.debian.org date the base image was built from, which keeps them fixed for a given base image digest. jq 1.8.2, shellcheck 0.11.0 and shfmt 3.13.1 keep their versions, and Semgrep runs in its own virtual environment.
- Raised the minimum Go version in `go.mod` from 1.26.9 to 1.26.10, which fixes the `crypto/x509` vulnerability GO-2026-6809 found by govulncheck.
- The issue-pull workflow runs at hours derived from the repository name instead of the same four hours as every other repository.

## v0.1.2, 2026-10-17

- Documentation only. The agent skill explains how to look up every endpoint, parameter and model with `go doc` or on pkg.go.dev, and declares its license.
- The skill no longer lists the API credentials under OpenClaw's `requires.env`, which kept OpenClaw from loading it until they were set. It requires only `go`; the credentials are still documented as what your program reads.
- The README points to the full API reference, and the examples in the README and the skill were checked against the current code.

## v0.1.1, 2026-10-17

- Documentation only. The README and `AGENTS.md` describe the daily regeneration workflow: what it checks, how it fixes failing checks, how it picks the next version and which paths a fix may not touch.

## v0.1.0, 2026-10-16

- Added `cerebras`, a REST client generated with oapi-codegen from Cerebras's OpenAPI document (Cerebras Cloud API, spec version 0.2.0, OpenAPI 3.1.0). It covers all 7 paths: chat completions, completions, the authenticated and public model listings, and TCP warming.
- Number fields are `float64` instead of oapi-codegen's default `float32`.
- `make generate` reads the current spec URL from the `.stats.yml` of Cerebras's Python SDK repo, downloads the spec from Stainless, and regenerates the client. The spec is not committed.
- Added the `go-cerebras` agent skill: `claude plugin install go-cerebras@psyb0t`, `codex plugin add go-cerebras@psyb0t`, `openclaw skills install @psyb0t/go-cerebras`.
