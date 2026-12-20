# ADR 0042: Rust 1.91.1 for the S3 runtime

- **Status:** accepted
- **Date:** 2026-12-20

## Context

The AWS SDK used by the S3 client depends on `aws-smithy-json`. Its first patched 0.62.x release, 0.62.7, requires Rust 1.91.1. See [RUSTSEC-2026-0661](https://rustsec.org/advisories/RUSTSEC-2026-0661.html) and finding 7 in the [security review](../security-review.md).

## Options

Keeping Rust 1.89 would keep the older parser and require an audit exception. Moving the minimum to 1.91.1 lets Cargo resolve the patched runtime while keeping the existing S3 SDK.

## Decision

Pin Rust 1.91.1 in the toolchain file and declare the same minimum for the application and RDP workspaces. Keep testing on the minimum compiler as required by [ADR 0002](0002-toolchain-and-msrv.md).

## Consequences

Building from source requires Rust 1.91.1 or later. Rustup installs the project toolchain automatically. The application and fuzz lockfiles use the patched S3 parser.
