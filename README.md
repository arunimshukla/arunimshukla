# Arunim Shukla

**GTM audits · Upstream fixes · Tools I built**

I audit public claims, reproduce software failures, and turn the evidence into clearer product stories and fixes that others can verify.

## GTM audits

I trace product and customer claims back to the evidence a buyer can check. In my SquadStack review, the canonical facts file gave a customer a 200% reduction in acquisition cost. The case study reported 70%. [Read the finding](https://github.com/arunimshukla/GTM-Teardowns/blob/194837a5a0a30e4f53251d49db45735b1905b173/SquadStack.ai.md#1-the-canonical-facts-file-disagrees-with-the-case-studies) · [Browse GTM Teardowns](https://github.com/arunimshukla/GTM-Teardowns)

<a name="merged-upstream"></a>

## Upstream fixes

- **[OpenAI Codex Security](https://github.com/openai/codex-security)** — Fixed source-coverage gaps that omitted Solidity and Vyper changes from scan inventories and ranking, and made `scan --patch` reject `no_change` results without a verification explanation. Maintainers merged all three fixes, with targeted red/green regressions. [PR #1020](https://github.com/openai/codex-security/pull/1020) · [PR #1021](https://github.com/openai/codex-security/pull/1021) · [PR #1306](https://github.com/openai/codex-security/pull/1306).

- **[Centrifuge Apps Functions](https://github.com/centrifuge/apps-functions) — Pinning API CORS** — Tightened the pinning worker’s origin allowlist to require HTTPS and an exact domain or subdomain match, while keeping HTTP localhost available for development. The maintainer confirmed both hostname-boundary regressions failed on the old code. [Merged PR #1](https://github.com/centrifuge/apps-functions/pull/1) · [Analysis](https://github.com/arunimshukla/open-source-fix-analysis/blob/main/README.md#centrifuge-apps-functions-1--pinning-api-cors-hostname-validation).

- **[Nethermind](https://github.com/NethermindEth/nethermind) — JWT authentication** — Found that a cached, previously valid JWT could be accepted after its explicit `exp` time. Fixed cached authentication to enforce expiration while preserving the valid-token fast path, with deterministic boundary regressions. [Merged PR #14228](https://github.com/NethermindEth/nethermind/pull/14228).

- **[Nethermind](https://github.com/NethermindEth/nethermind) — Engine API JWT timestamp validation** — Fixed a mismatch between the HS256 fast path and IdentityModel. Explicit expiry now applies to zero timestamps as well, and claims the fast path cannot read go through the library validator. Added regressions for expiry, duplicate claims and parser selection. [Merged PR #16628](https://github.com/NethermindEth/nethermind/pull/16628) · [Analysis](https://github.com/arunimshukla/open-source-fix-analysis/blob/main/README.md#nethermind-16628--engine-api-jwt-timestamp-validation).

- **[Nethermind Juno](https://github.com/NethermindEth/juno) — JSON-RPC notifications** — Fixed error responses incorrectly sent to notifications, including when WebSocket admission was saturated. Added regression coverage for notification-only and mixed requests while preserving replies to requests with IDs. [Merged PR #4146](https://github.com/NethermindEth/juno/pull/4146) · [Merged PR #4199](https://github.com/NethermindEth/juno/pull/4199).

- **[Nethermind Juno](https://github.com/NethermindEth/juno) — Message status RPC** — A single missing execution status could prevent `starknet_getMessagesStatus` from returning any results. Fixed RPC v0.9 and v0.10 to skip those entries and preserve valid statuses in receipt order, with regression coverage in both versions. [Merged PR #4280](https://github.com/NethermindEth/juno/pull/4280).

- **[Samsung CredSweeper](https://github.com/Samsung/CredSweeper)** — Fixed CRX3 parsing so the scanner could inspect modern Chrome extensions for exposed credentials. Added regressions for valid and malformed headers. [Merged PR #951](https://github.com/Samsung/CredSweeper/pull/951).

- **[Promptfoo ModelAudit](https://github.com/promptfoo/modelaudit)** — Corrected format detection so valid SafeTensors files reach the native scanner when their headers resemble compressed input. My changes landed via [maintainer PR #1863](https://github.com/promptfoo/modelaudit/pull/1863).

- **[Promptfoo MCP Agent Provider](https://github.com/promptfoo/mcp-agent-provider)** — Replaced estimated OpenAI token counts with measured usage across agent iterations, removed unsupported cost estimates, and added real-SDK regressions. Fixed compatibility with legacy SSE servers by retrying after Streamable HTTP negotiation failed. [Merged PR #95](https://github.com/promptfoo/mcp-agent-provider/pull/95) · [Merged PR #96](https://github.com/promptfoo/mcp-agent-provider/pull/96).

- **[Google Skill Reach](https://github.com/google/skill-reach)** — Preserved evaluation metadata across CSV and JSONL exports and imports, preventing neutral tool calls from being scored as false positives after a round trip. [Merged PR #23](https://github.com/google/skill-reach/pull/23).

- **[Solana IDL](https://github.com/solana-foundation/idl)** — Fixed history reconstruction to report RPC failures that could otherwise silently return incomplete results. [Merged PR #17](https://github.com/solana-foundation/idl/pull/17).

- **[Sourcify](https://github.com/argotorg/sourcify)** — Repeated requests after a completed no-match similarity verification launched redundant bytecode fetches, searches and jobs. I added a configurable cooldown that rejects immediate retries with HTTP `429` and `Retry-After`, backed by persisted job history and regression tests. The PR reports 38 passing focused tests, including 13 new cases. [Merged PR #3002](https://github.com/argotorg/sourcify/pull/3002).

- **BlobKit** — Direct EIP-7594 blob submissions required a custom signing method that standard ethers wallets lack. I added support for standard ethers wallets, preserved the existing custom signer flow, and added three tests covering both signer types and the error for unsupported signers. [Merged PR #116](https://github.com/ETHCF/blobkit/pull/116).

- **Microsoft's [Web Dev for Beginners banking API](https://github.com/microsoft/Web-Dev-For-Beginners/pull/1927)** — Deleting a transaction removed the ledger entry but left the account balance unchanged. I fixed the reconciliation bug, made the Express app importable for testing, and added an HTTP regression test covering the create-delete cycle. [Merged PR #1927](https://github.com/microsoft/Web-Dev-For-Beginners/pull/1927).

- **OSS Verify** — I found that indirect library inputs could bypass allocation instrumentation and repeated lock files could hide conflicting binary hashes. Maintainers reproduced 16 failing regression cases on the original code and merged my changes via [maintainer PR #13](https://github.com/theorem-labs/oss-verify/pull/13). [Read the fix analyses](https://github.com/arunimshukla/open-source-fix-analysis) · [Full upstream record](UPSTREAM.md#merged-upstream)

## Tools I built

The AI Security Job Alert Agent checks first-party ATS boards and remote job feeds every 15 minutes. It filters for eligible roles and deduplicates listings before sending email. The repository includes a reusable configuration and tests for the watcher and dispatcher. [Explore the job alert agent](https://github.com/arunimshukla/ai-security-job-alert-agent)

## Contact

[LinkedIn](https://www.linkedin.com/in/arunimshukla) or
[Twitter (X)](https://x.com/arunim_shukla)
