# CLAUDE.md

The project rules live in the docs imported below; they are binding, not suggestions.

## Working Rules for Claude

- **Small steps.** After every file change or test run, stop and evaluate the next step.
- **Never weaken enforcement to get green.** If a style error or an architecture test fails, fix the code. Don't lower an `.editorconfig` severity, add a `NoWarn`, or add an exemption to `Tests/Architecture/` unless the user agrees.
- **Docs describe the current state only.** Don't record what changed, what was removed, or how things used to work; that goes in the commit message. If a change makes a doc statement false, edit or delete the statement.

## Reference Implementation

`CarsController` is the reference CRUD feature: copy its shape for new resources.

- Tests are integration tests over `WebApplicationFactory<Program>` (see `Tests/Api/CarsControllerTests/CarsControllerTestBase.cs`), so `[ApiController]` validation (400) and unhandled exceptions (500) are exercised for real. Only `IDocumentDatabaseWrapper` is replaced with a substitute.
- Commands return `Task`, so "not found" on update/delete is signalled with `CarNotFoundException` and mapped to 404 in the controller.
- FluentAssertions is pinned to 7.x: 8.x requires a commercial license.

## Known Gaps

`FooController` is a minimal example that doesn't follow the current standards: `GET api/foo` reads through `GetFoo`, and `PUT api/foo` writes through `SetFoo`. Its tests mock Domain handlers instead of wrappers, and `GetShould.ReturnOk` uses MSTest `Assert`. `FooRepository` also points at a real `https://foo.com`. Copy `CarsController` for new features, not Foo.

## Project Docs

@README.md
@CONTRIBUTING.md
@TESTING.md
@REVIEW.md
