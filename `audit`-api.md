# `audit`
Provides primitives for auditing a computer's filesystem contents.

## `pubkey()`
Gets the Ed25519 auditing public key.
### Returns
1. `string` The auditing public key.

## `generateAuditReport(nonce)`
Generates and signs an audit report.
### Parameters
1. `nonce`: `string` Arbitrary additional data to be included in the audit report.
### Returns
1. `string` The audit report. Includes the supplied `nonce`, the computer ID, and the directory digest for `/` separated by tab.
1. `string` The signature for the audit report, signed with the auditing public key.

## `getDirectoryDigest(path)`
Generates a directory digest for a path.
### Parameters
1. `path`: `string` A path.
### Returns
1. `string` The directory digest for the path.
### Notes
The directory digest is calculated using the algorithm in the following pseudocode:
```py
def getDirectoryDigest(path):
    if fs.isFile(path):
        return blake2s(fs.read(path), "file")
    summary = ""
    for entry in fs.list(path):
        summary += entry + "\t" + getDirectoryDigest(path + "/" + entry).hex() + "\n"
    return blake2s(summary, "dir")
```