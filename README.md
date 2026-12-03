# SocialMediaScraper Spack installation verification

Provider-maintained package proposal prepared with AI assistance. [SocialMediaScraper website](https://socialmediascraper.org/) · [API documentation](https://socialmediascraper.org/docs/) · [20 scenario guides](https://github.com/aistudio12/socialmediascraper-mcp/blob/724ae6103d7f12b5212e3e60ad5399f2b64fd36e/docs/skills/index.md).

This source repository is an installation-test harness, not an accepted official Spack package. Installation, upstream PR acceptance and registry publication are separate. Current source has not yet passed actual Spack installation. See the actual workflow result, not this plan, for verified scope.

The recipe uses the existing SHA256-fixed Node archive 0.1.1 (its unchanged MCP serverInfo reports 0.1.0), a fixed source snapshot for the lock/test and eight integrity-locked npm dependencies. It requires Node >=20 and npm >=10; lifecycle scripts are disabled and npm configurations isolated. Source/plugin client MIT; the Spack recipe contribution follows the upstream Apache-2.0 OR MIT license. npm dependencies retain their respective license files.

The four tools are `search_operations`, `inspect_operation`, `preview_request` and `execute_request`. Local discovery and request previews do not need a provider key. The 197-operation catalog is dated; current fields, optional headers, availability and prices may differ. A synthetic preview uses operation `tiktok_profile`, parameters `{"handle":"synthetic_spack_example"}` and idempotency key `spack-synthetic-preview`. This is example input, not a real user or response.

Paid execution is disabled by default. Real social data requires a separate provider account, key, balance and explicit opt-in, with a positive process budget and price/version confirmation. Local budgets are not account-level billing caps. No real social-data, provider/model or paid request is allowed in verification. GUI clients and hosted OAuth are not verified by stdio testing.

Planned cloud validation uses standard public Ubuntu runners and an explicit externally supplied Node/npm. It must actually resolve/install with Spack, validate source hashes/eight dependency versions/licenses, invoke the installed launcher through the original 18 MCP assertions, run the native Spack test suite and uninstall. External runtime validation does not establish a source-built Node toolchain or other platforms. No package should be submitted before these checks pass.
