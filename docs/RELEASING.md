# Releasing Coda

Open **Actions → Release → Run workflow**, select **main**, and enter a stable
version such as `3.0.1` or `v3.0.1`. The workflow:

1. Validates the version and rejects existing tags or older versions.
2. Updates `pyproject.toml` and runs all five binding test suites.
3. Pushes the version commit and annotated `v` tag atomically to `main`.
4. Builds the platform wheels and native libraries from that exact commit:
   Linux (glibc and musl), Windows and macOS, each for x86-64 and AArch64.
5. Publishes to PyPI and creates a GitHub release with generated notes and assets.
6. In parallel with step 5, installs each macOS wheel on a macOS runner of its
   architecture and parses a document with it, since Linux, where they are built,
   cannot load them.

Publishing does not wait for step 6, because GitHub is often short of macOS
runners. When step 6 fails, the run is marked as failed although the release is
out. If a macOS wheel is broken:

- If the `Publish` job has not started, cancel the run and check that neither
  PyPI nor GitHub has the release.
- If the release is out, yank it on PyPI and delete the wheel from the GitHub
  release. When the wheel fails because of its native library, delete that
  architecture's `libcoda_ffi-*-macos` files too, which hold the same build.

Then release a new version with the fix.

You do not need to edit the version, commit, tag, or push locally. If the version
was already updated on `main`, the workflow creates only the tag.

The existing `release` environment and PyPI trusted publisher configuration are
used. Repository rules must allow the workflow's built-in `GITHUB_TOKEN` to push
to `main` and create release tags. The workflow does not bypass branch protection:
if a rule rejects either update, the atomic push leaves both refs unchanged.

If building or publishing fails after the push, use **Re-run failed jobs** on
that run. If the workflow itself needs a fix, merge the fix first, then start a
new run from **main** with the same version and **retry_existing_tag** enabled.
This builds and publishes the existing tag's exact commit using the updated
workflow, without changing the tag or creating another version commit. The tag
must already exist, and its version must match `project.version` in
`pyproject.toml` at the commit the tag points to.

If PyPI publishing succeeded but GitHub release creation failed, create the
GitHub release from the existing tag and attach the saved run artifacts. First
check the result of step 6 for that run, and leave out the files of a broken
macOS wheel.
Publishing that version to PyPI again is not supported.

Manual tag pushes still work, but the tag version must match `pyproject.toml`.
The jobs that prepare and publish a release are serialized, so two runs cannot
publish concurrently.
