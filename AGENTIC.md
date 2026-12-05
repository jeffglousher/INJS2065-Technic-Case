# Working on the INJS2065 holder

Use `cad/current.model.json` and its matching `cad/current.limo`. Preserve
construction features, identifiers, dimensions, assembly poses and named views
when changing documentation or file organization.

The print project is `print/servo-holder.3mf`. See `docs/validation.md` for the
release record and `docs/retention-trial.md` for the experimental latch. Current references are
`docs/validation.json`, `docs/model-reference.json`, `docs/dimensions.json` and
`docs/gallery-sources.json`. Use `uv run python tools/verify-print.py` for saved artifact
checks and `uv run python tools/slice-print.py` for a fresh native slice. Update evidence
only after checks pass; do not change reference hashes to conceal a failure.

Keep the README concise, with assembly instructions in `docs/assembly.md` and
technical workflow in `docs/workflow.md`. Gallery geometry comes from the prepared
print meshes, with hash-verified reference hardware. Qualify a CAD replay before
replacing those meshes. Printability does not establish force, strain or lifetime.
Do not start a printer job without an instruction to print.

Keep new temporary work under ignored `.build/` or a system temporary directory.
Existing generation scripts use ignored `local/` for working files.
Preserve unrelated files and active runtimes. Publish changes through PRs to
`main`, preserving shared Git history.
