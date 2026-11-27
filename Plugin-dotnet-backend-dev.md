# Plugin: dotnet-backend-dev

`dotnet-backend-dev` is a toolkit for .NET backend services with Clean Architecture, DDD, and EF Core. Its skills create the usual parts of such a service and its tests, and follow one hub of backend conventions. Its source is in [`dotnet/dotnet-backend-dev`](https://github.com/Vasar007/vasar-plugins-marketplace/tree/main/dotnet/dotnet-backend-dev).

Install it:

```text
/plugin install dotnet-backend-dev@vasar-plugins-marketplace
```

## Read this first

This plugin is not generic. Most of its templates assume a private shared framework of guard and wrapper types. Use it as a base for your own conventions, or in a project with the same layout.

## What it holds, by job

- Conventions hub: skill `dotnet-conventions` covers API controllers, application services, configuration and options, domain models, EF Core persistence, logging, object mappers, security, and testing.
- Domain: skills `create-domain-model`, `create-primitive-wrapper`, and `create-exception`.
- Persistence: skills `create-ef-entity` and `add-migration`.
- API: skills `update-swagger-spec` and `create-controller`, for a spec-first OpenAPI definition.
- Integration and mapping: skills `create-external-client` and `model-mapping`.
- Configuration, resources, and logs: skills `add-configuration-option`, `create-string-resource`, and `add-session-logging`.
- Security: skill `handle-sensitive-data` keeps credentials, secrets, and PII out of logs and serialized forms.
- Tests: skill `create-tests`, command `write-tests`, and agent `test-engineer`. For one class, the main session writes the tests. For several targets, a module, or a project, the command dispatches one `test-engineer` agent for each target.

## Typical requests

- "Review this controller against the .NET backend conventions."
- "Add a domain model for an order."
- "Add a migration for the new column."
- `/dotnet-backend-dev:write-tests <class, folder, or project>`

## Requirements

- The .NET SDK. The units build and test with it.
- The plugin `dev-essentials`. The manifest declares it as a dependency, so Claude Code installs it with this plugin.

## See also

[[Plugin-dev-essentials]] has the build rules skill `dotnet-build-test`.
