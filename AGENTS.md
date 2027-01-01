# Agent notes

- **Before you change anything, read the [framework goals](https://github.com/jtrefry/rattle-framework/blob/main/docs/goals.md) and [how the libraries fit together](https://github.com/jtrefry/rattle-framework/blob/main/docs/dependencies.md).** If a change works against them, stop and raise it. The [rules for every library](https://github.com/jtrefry/rattle-framework/blob/main/AGENTS.md) are there too.
- Develop on the Linux VM. Build and run there.
- Work on a branch. Commit and push only when asked.
- One change at a time.
- Follow `serde_json` as the design guide. Encode and decode explicitly.
- Keep this library minimal. Leave names and layout ready to grow.
- Use the Rust dialect and Bazel. Start each file with `SPDX-License-Identifier: MIT`. Put no copyright notice of our own on anything, and keep every notice of an outside project.
- Return `Result` from parse.
- Reading a value back gives exactly what the JSON holds, and nothing for another type. The contracts of `as_i64` and `as_bool` say both.
- `specs/Lib.antt` says what the functions return, in its own words. When you change what a function does, change its rule there first, and then the code and the proof in `proofs/`. Never weaken a contract to make it pass.
- In the Rust dialect `==` on text promises nothing. Use `is_same` from `src/text.rt` where a proof needs the answer.
- Write unit tests. A change is done when `bazel test` passes.
- Point the README at [rattle-framework-api](https://github.com/jtrefry/rattle-framework-api).
- Local Bazel builds use sibling clones under the parent folder. Publish with a git tag.
