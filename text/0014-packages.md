# RFC 0014: Packages

| | |
|---|---|
| **Status** | Accepted |
| **Authors** | Paco Core Team |
| **Created** | 2026-09-26 |

## Summary

A Paco package is a module in its own version-control repository. A program declares its dependencies in a `paco.mod` manifest, each one identified by its repository URL and pinned to a version tag. There is no central registry. `paco get` fetches dependencies and records the exact commit of each in `paco.lock`; `paco mod tidy` reports dependencies that are declared but unused, or used but undeclared. A module's `paco.mod` may declare the range of core compiler versions it supports. A program links only the modules it imports and builds to a single binary.

## Motivation

Every program beyond a single file needs code written by someone else. A package system has to answer three questions: how a dependency is named, how a specific version of it is chosen, and how it is fetched.

A central registry answers the naming question with a namespace it owns. That namespace needs hosting, a governance policy, and an answer to name squatting. Version-control hosts already provide globally unique names (a domain plus a path) and immutable-by-convention version markers (tags). Building on them gives every package a name without any new infrastructure, and lets anyone publish by pushing a tag.

A build also has to be reproducible. The same manifest must produce the same dependency code on every machine, even if a tag is later moved.

## Guide-level explanation

A dependency is imported by its URL-shaped module path. The last path segment is the name the module is bound to:

```paco
module main;

use example.com/team/json;             // referred to as json::
use example.com/team/json as parser;   // alias

fn main() {
    let value = json::parse("{\"a\": 1}");
}
```

The standard library is imported with `::` paths (`use stdlib::io;`); an external module always has a domain as its first segment and `/` between segments. As with any import, the whole module is bound and every call site stays qualified ([RFC 0012](0012-modules-and-visibility.md)).

The project's `paco.mod`, a TOML file at its root, names the module and lists its dependencies, each pinned to a tag:

```toml
module = "example.com/me/myprogram"

[dependencies]
"example.com/team/json" = "v1.2.0"
```

`paco get` reads `paco.mod`, fetches each dependency at its tag into a local package cache, does the same with what the `paco.mod` of each dependency lists, and writes `paco.lock` recording the exact commit each tag resolved to. The project lists only the modules its own files import. `paco build` and `paco run` then resolve every `use example.com/...` against those fetched sources. `paco mod tidy` compares the manifest against the `use` declarations in the project's source files and reports each dependency that is never used, each one that only another dependency needs, and each external `use` with no matching entry.

A dependency can also point at a local directory, for working on two modules side by side:

```toml
[dependencies]
"example.com/team/json" = { path = "../json" }
```

A library states which core compiler versions it supports:

```toml
module = "example.com/team/json"
paco = ">=0.4, <0.6"
```

If the running compiler is outside a module's range, the build stops before compiling with an error naming the module and the required range.

## Reference-level explanation

**Identity.** A module is identified by a path of the form `domain/segment/...`. One repository holds exactly one module; the repository's URL is the module path, fetched over `https://<module path>`. A tag on that repository names a version of that module. Tags follow semantic versioning. A tag with a pre-release suffix, such as `v1.2.0-rc.1`, is a version like any other, lower than the version it leads to. Only a tag that some `paco.mod` names is ever used, so a pre-release is used only when the project or one of its dependencies names it.

**Manifest.** `paco.mod` is TOML with these fields:

| Field | Required | Meaning |
|---|---|---|
| `module` | yes | This module's own path. |
| `dependencies` | no | A table from module path to source: a tag string, or a table `{ path = "<dir>" }` for a local directory relative to this `paco.mod`. |
| `ffi` | no | An array of modules allowed to contain `extern` or `unsafe` ([RFC 0018](0018-ffi-and-unsafe.md)): keys of `dependencies`, or modules that a dependency needs. Any other entry is malformed. |
| `paco` | no | A comma-separated list of version constraints (`>=`, `<=`, `<`, and so on) that the running core compiler version must all satisfy. |

A malformed `paco.mod` is a compile error, never a silent fallback.

**Version selection.** A program has one version of each module. `paco get` starts from the project's `paco.mod` and follows the `paco.mod` of every module it leads to:

1. Two tags are compatible when they have the same major version, or the same minor version while the major is 0. A tag that is not a semantic version is compatible only with itself.
2. Of the compatible tags asked for, the highest is used. A newer tag that no `paco.mod` asks for is not, so the same files give the same versions on any day.
3. Two incompatible tags of one module are an error that names both tags and the modules that lead to each. An error leaves `paco.lock` as it was.
4. A tag in the project's own `paco.mod` is raised when a dependency asks for a higher compatible one, and `paco get` says so.
5. `branch`, `rev` and `path` count only in the project's own `paco.mod`, where they replace every other request for that module. In a dependency's `paco.mod` they are an error, because they do not identify a version, unless the project lists the module itself.
6. Modules may depend on each other in a cycle.

**Resolution.** A `use` of a domain path resolves to the declared dependency whose path is the longest prefix of it. A `use` with no matching dependency is an error that names the missing entry. In the project's own files, only its own `dependencies` count, even when another dependency brings the module in.

**Lock file.** `paco get` writes `paco.lock`, an array of `[[package]]` entries, one for each module of the program, each with its `path`, the `tag` that was selected, and the `commit` it resolved to. When the project's own `paco.mod` has a lower tag than the selected one, the entry records it as `requested`. On later runs, a dependency whose declared tag still matches its lock entry is checked out at the locked commit, not at whatever the tag points to now. Changing the tag in `paco.mod` triggers a fresh resolution for that dependency. Local `path` dependencies are not fetched, cached, or locked.

**Package cache.** Fetched dependencies live in a shared cache, `$PACO_PKG_CACHE`, else `~/.paco/pkg`, one directory per module path and commit, so two projects can use two commits of the same tag or branch. When `paco.lock` has the commit, `paco get` uses that directory and only needs the network if it is missing. When it doesn't, `paco get` asks the repository which commit the tag or branch points to. `paco build`, `paco run` and `paco check` look only at the directory of the locked commit. Concurrent `paco get` runs sharing the cache do not corrupt it.

**Compiler version range.** Before compiling, the compiler checks the root module's `paco` range and the `paco` range of every fetched dependency against its own version. A range compares only `major.minor.patch`: its constraints have no pre-release suffix, and a pre-release of the compiler counts as the version it leads to, so `0.1.0-beta.1` satisfies `>=0.1.0`. Any mismatch is an error.

**Linking.** A program includes only the modules it imports, directly or transitively. The output is a single binary. A program whose imported modules contain no `extern` blocks links statically; importing a module that binds a foreign library affects only the programs that import it ([RFC 0018](0018-ffi-and-unsafe.md)).

## Drawbacks

A dependency depends on its host. If the upstream repository is deleted or made private, a fresh machine cannot fetch it, even with a lock file.

Names are tied to hosting. Moving a repository to a different host changes its module path and every `use` line that imports it.

Fetching requires `git` on the developer's machine.

## Rationale and alternatives

A central registry gives short names and a single authority to resolve them. It also requires hosting, a namespace policy, and ongoing moderation, and it makes the registry a single point of failure for every build. URL-based identity needs none of this and works with any git host.

Resolving a tag at every build is simpler than a lock file, but a force-moved tag would then silently change the code a program builds against. Locking the commit makes a build reproducible from `paco.mod` plus `paco.lock`.

Using the newest published version that fits, as Cargo does, gives a project fixes sooner, but the versions it gets depend on the day `paco get` runs. Making a project list everything its dependencies need was the first design. A library could then not start using another one without breaking every project that uses it.

Allowing several modules per repository, each versioned separately, would let related modules share one repository. Tags are per repository, so this would need per-directory version markers that git does not provide. One module per repository keeps a tag's meaning unambiguous.

Leaving compatibility with the compiler to documentation was considered. A declared `paco` range lets the toolchain report an incompatible library before compilation produces confusing type errors inside it.

## Prior art

Go modules identify dependencies by source-control URL and version tag, with `go get` and `go mod tidy` as the fetch and reconcile commands, a module cache under the user's home directory, and the highest requested version as the one that is used. Cargo's `Cargo.lock` and npm's `package-lock.json` record exact resolved versions for reproducible builds. crates.io and npm are the central-registry model.

## Unresolved questions

None.

## Future possibilities

A vanity import domain, a dedicated hostname that redirects to the real repository location, would make module paths independent of the hosting provider. It needs HTTP-based path resolution that fetching does not specify today, and can be added later as an alias without breaking existing imports.

A mirror or caching proxy could protect builds against an upstream repository disappearing.

## Changes

- 2026-12-31, [pacolang/paco#719](https://github.com/pacolang/paco/issues/719): the package cache has one directory per commit, where it had one per tag.
- 2026-12-31, [pacolang/paco#635](https://github.com/pacolang/paco/issues/635): `paco get` follows the dependencies of dependencies and selects one version of each module.
- 2026-12-30, [pacolang/paco#455](https://github.com/pacolang/paco/issues/455): says what a pre-release suffix means in the tag of a dependency and in a `paco` range.
- 2026-12-30, [pacolang/paco#367](https://github.com/pacolang/paco/issues/367): adds the `ffi` field, the dependencies a project trusts to run native code.
