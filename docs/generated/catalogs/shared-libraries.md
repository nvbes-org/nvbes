---
title: Bibliothèques Partagées (Rust & TypeScript)
description: Répertoire exhaustif des packages et crates partagés au sein du workspace.
---

> Ce document est auto-généré à partir de l'analyse des workspaces Cargo et pnpm.

## 🦀 Bibliothèques Rust (`libs/rust/`)

Total : **9 crates partagées**

| Crate | Chemin | Version | Dépendances internes |
| :--- | :--- | :--- | :--- |
| **`nvbes-account-service`** | `libs/rust/account` | `10.3.0` | `nvbes-identity-sdk`, `nvbes-core`, `nvbes-dpop`, `nvbes-observability` |
| **`nvbes-email-scaleway`** | `libs/rust/adapters/email-scaleway` | `0.1.0` | `nvbes-core`, `nvbes-email` |
| **`nvbes-core`** | `libs/rust/core` | `0.6` | `tokio`, `tower-http`, `utoipa` |
| **`nvbes-dpop`** | `libs/rust/dpop` | `1` | `sqlx`, `tokio`, `serde` |
| **`nvbes-email`** | `libs/rust/email` | `0.23.41` | `nvbes-core`, `tonic` |
| **`nvbes-identity-service`** | `libs/rust/identity` | `10.3.0` | `nvbes-core`, `nvbes-dpop`, `nvbes-email`, `webauthn-rs` |
| **`nvbes-identity-sdk`** | `libs/rust/identity-sdk-backend` | `0.1.0` | `async-trait`, `reqwest`, `serde`, `serde_json`, `urlencoding`, `thiserror`, `base64`, `sha2`, `rand`, `tokio` |
| **`nvbes-observability`** | `libs/rust/observability` | `0.1.0` | `nvbes-core`, `tracing-subscriber`, `opentelemetry`, `opentelemetry_sdk`, `opentelemetry-otlp`, `pyroscope`, `tracing-opentelemetry` |
| **`nvbes-test-utils`** | `libs/rust/test-utils` | `0.1.0` | - |

## 🟦 Bibliothèques TypeScript / SDKs (`libs/ts/`)

Total : **5 packages partagés**

| Package | Chemin | Version | Description / Rôle |
| :--- | :--- | :--- | :--- |
| **`@nvbes/account-sdk-core`** | `libs/ts/account-sdk-core` | `0.1.0` | OpenAPI specification for nvbes Account - cross-language SDK generation |
| **`@nvbes/email-ui`** | `libs/ts/email-ui` | `0.1.0` | React Email design system and transactional email templates for nvbes |
| **`@nvbes/http-client`** | `libs/ts/http-client` | `0.1.0` | Shared fetch transport with runtime DTO validation |
| **`@nvbes/identity-sdk-core`** | `libs/ts/identity-sdk-core` | `0.1.0` | OpenAPI specification for nvbes Identity - cross-language SDK generation |
| **`@nvbes/identity-sdk-web`** | `libs/ts/identity-sdk-web` | `0.1.0` | nvbes Identity SDK for web browsers (secure cookies) |
