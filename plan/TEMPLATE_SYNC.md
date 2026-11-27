# Template sync (not applicable)

**FreeAgent Faircopy** is a product repository descended from [csharp-oss-template-full](https://github.com/markheydon/csharp-oss-template-full). It is not the source of truth for generating [csharp-oss-template](https://github.com/markheydon/csharp-oss-template).

To contribute structural or Dev Container improvements, land them in the upstream template repositories first, then pull relevant changes into Faircopy when needed.

Optional stack removal (`scripts/remove-aspire.sh`, `scripts/remove-spec-kit.sh`) remains available here if you later want a slimmer toolchain; CI still verifies those scripts in [verify-stack-scripts.yml](../.github/workflows/verify-stack-scripts.yml).