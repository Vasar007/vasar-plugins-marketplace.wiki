# Research on .NET skills and tests of saved data

On December 12, 2026, the study compared two collections with [dotnet-backend-dev 1.8.4](https://github.com/Vasar007/vasar-plugins-marketplace/tree/7d901666ac70ecc26060c3124479aa1d9cded266/dotnet/dotnet-backend-dev).
One example deserves a test. It can read a new value from memory while the database still holds the old value. (state on 2026-12-24: tested, no change)

## TL;DR

- [Sources](#sources) cover EF Core, APIs, tests and Azure clients.
- [Findings](#findings) favor a small change to an example over another plugin.
- [Candidate](#candidate) describes how to test the saved value.
- [Limits](#limits) explain what the study did not measure.
- [Corrections of December 24, 2026](#corrections-of-december-24-2026): the result of the model test.

## Sources

The .NET team maintains [dotnet/skills](https://github.com/dotnet/skills/tree/11b7f5ffa8d773555ec100c3a615a33aed62af3c) at the December 11 snapshot.
The comparison covers `dotnet-data` 0.1.6, `dotnet-test` 2.0.0, `dotnet-aspnetcore` 0.1.2 and parts of `dotnet` 0.2.7.
Microsoft maintains [microsoft/skills](https://github.com/microsoft/skills/tree/97ff865966d669c47be27703977f30df64d3533b) at the December 8 snapshot.
Its `azure-sdk-dotnet` 1.0.0 folder contains 29 skills.

The [.NET license](https://github.com/dotnet/skills/blob/11b7f5ffa8d773555ec100c3a615a33aed62af3c/LICENSE) and [Microsoft license](https://github.com/microsoft/skills/blob/97ff865966d669c47be27703977f30df64d3533b/LICENSE) are MIT.
Copies or substantial portions must keep the respective copyright and permission notice. The proposal uses no source text.

## Findings

Of 56 points, 17 already have a counterpart, 38 need no change and one led to a test of the stored value.

| Subject | Decision | Evidence |
| --- | --- | --- |
| Data access | Keep the local migration rules. | The web scaffold applies a migration. The [local guide](https://github.com/Vasar007/vasar-plugins-marketplace/blob/7d901666ac70ecc26060c3124479aa1d9cded266/dotnet/dotnet-backend-dev/skills/add-migration/SKILL.md#L38-L50) asks for explicit permission. |
| APIs | Keep the contract of each project. | The marketplace starts from an OpenAPI contract. A new endpoint style or enum format can change existing clients. |
| Tests | Test the stored value before any edit. (state on 2026-12-24: tested, keep the example) | The [query guide](https://github.com/dotnet/skills/blob/11b7f5ffa8d773555ec100c3a615a33aed62af3c/plugins/dotnet-data/skills/optimizing-ef-core-queries/SKILL.md#L149-L160) explains tracking. The [test guide](https://github.com/dotnet/skills/blob/11b7f5ffa8d773555ec100c3a615a33aed62af3c/plugins/dotnet-test/skills/test-authoring/references/test-code-changes.md#L107-L110) asks for evidence of the stored result. |
| Azure | Keep each service guide optional. | The [identity example](https://github.com/microsoft/skills/blob/97ff865966d669c47be27703977f30df64d3533b/.github/plugins/azure-sdk-dotnet/skills/azure-identity-dotnet/SKILL.md#L287-L294) catches the base type first. The next handler names [a subclass](https://learn.microsoft.com/en-us/dotnet/api/azure.identity.credentialunavailableexception?view=azure-dotnet). This order conflicts with [CS0160](https://learn.microsoft.com/en-us/dotnet/csharp/misc/cs0160). |

## Candidate

Start with the current example. (state on 2026-12-24: the test ran)
The [repository example](https://github.com/Vasar007/vasar-plugins-marketplace/blob/7d901666ac70ecc26060c3124479aa1d9cded266/dotnet/dotnet-backend-dev/skills/create-tests/examples/repository-tests.md#L168-L184) uses the same repository to update and read a customer.
If the lookup uses [FindAsync](https://learn.microsoft.com/en-us/ef/core/change-tracking/entity-entries#find-and-findasync), it can return a tracked object without reading the database.

Ask for an update test. First run it on working code.
Then save a revision alone and change the name in memory after the save. The affected row count stays positive.
A useful test fails on the wrong stored name. If the current example already produces that test, leave the example unchanged.
Otherwise, try the [EF Core test pattern](https://learn.microsoft.com/en-us/ef/core/testing/testing-with-the-database).
Read the column independently. A test can also clear its own tracker after the write.
Another context must share the transaction.

No install has a measured advantage. The local example needs no additional tool or permission.
The external test package lists skills in both client manifests. Its Claude Code manifest also lists ten agents.
The Azure SDK folder has a Claude Code manifest. Codex loading of that package remains open.

## Limits

This was a source review. It covered the data and test skill entries, the Web API entry and the Azure identity entry in detail.
The study screened the remaining units and sampled scripts, references and test material.
It did not compile the snippets, run model tests, install plugins or measure the cost of loading them. (corrected on 2026-12-24, see below)

## Corrections of December 24, 2026

- The test: the page says that one example deserves a test. It ran on December 12, 2026: two requests, three times each, on two models. All 12 tests read the stored name through a fresh context, caught the lost write and passed after the repair, so the example stays. The runs cost USD 2.65 at list prices. See [[Research-Run-Report]].
- Limits: the page says that no model tests ran. The review itself ran none, and the test above came after it.
