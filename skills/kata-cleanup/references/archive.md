# Retire and recover SPEC.md

Preserve the exact agreed Git blob in Kata before removing the working copy.
The archive belongs on the original iteration. Retain all earlier versions.
Use the host's available binary-safe file, Git and JSON tools. Avoid shell
text conversion, clipboard copies and transcription by the model.

## Archive

1. Resolve `flow.spec_commit` and compare the checked-in specification to
   the working copy and index using Git's path-specific conversions. Stop on
   unagreed differences. Obtain the object ID of `<commit>:SPEC.md` and
   the raw bytes with `git cat-file blob <blob-id>`. Check the UID in the
   agreed document. Confirm the contents are suitable for the project ledger.
2. Use an archive entry in the iteration body for each specification commit.
   Before writing, look for a matching entry and verify any existing parts.
   Reuse valid archives. For new ones split raw bytes into consecutive parts
   of at most 24 KiB. Base64-encode each part separately without line wrapping.
   This conservative chunk size keeps individual comments small.
3. Post each part to that iteration using `kata comment <iteration-uid> --body-file <path> --idempotency-key <key> --json`.
   Use an ASCII file with a header line and the encoded data on its own
   line, for example:

   ```text
   SPEC.md archive <spec-commit> <blob-id> part 1/2
   <base64>
   ```

   Use a stable key per iteration, specification commit and part number.
   Save each returned `comment.uid`. On interruption locate and verify
   existing parts before retrying. Keep temporary files outside the repository.
4. Append a compact index to the iteration body using
   `kata edit <iteration-uid> --body-file <updated-body-path>`. Preserve the
   existing objective and entries. Include iteration UID, specification
   commit, blob ID, total byte length and ordered part numbers with full
   comment UIDs. Recheck for concurrent edits before and after the write.
5. Read the stored index and parts back from Kata and perform the verification
   below. Compare to the original bytes. Only after exact agreement may
   cleanup proceed. On any failure keep the specification and its history.

## Verify and restore

Use the entry matching the iteration UID and agreed `flow.spec_commit`.
For each part use `kata show <iteration-uid> --thread <comment-uid> --json`.
Select the exact UID in `comments`, check its issue UID and header, and
decode the payload from `body`. Reject missing, conflicting, edited or
misordered parts. Concatenate decoded bytes in order. Verify byte count
and Git blob ID using `git hash-object --no-filters <temporary-file>`.
Compare with the agreed Git blob whenever available. This works even after
the original commit becomes unreachable if the verified index survives.

For a requested recovery, have `kata-env` confirm the checkout, branch,
project and document identity. Preserve any differing file. Restore the
verified content with repository checkout conventions and check the Git
blob after indexing. Record the restoration commit and update
`flow.spec_commit` on the same iteration. Keep the previous archive.
Agree amendments separately. If recovery is uncertain, preserve available
data and report the discrepancy. Never silently replace the iteration,
daemon or database.
