# `crypto`
Provides cryptographic primitives.

## `randBytes(length)`
Generates an amount of cryptographically secure pseudorandom bytes.
### Parameters
1. `length`: `integer` The amount of bytes to generate.
### Returns
1. `string` The bytes generated.

## `sha256(data)`
Hashes a string using SHA-256.
### Parameters
1. `data`: `string` The data to hash.
### Returns
1. `string` The hash.

## `sha384(data)`
Hashes a string using SHA-384.
### Parameters
1. `data`: `string` The data to hash.
### Returns
1. `string` The hash.

## `sha512(data)`
Hashes a string using SHA-512.
### Parameters
1. `data`: `string` The data to hash.
### Returns
1. `string` The hash.

## `blake2s(data [, key])`
Hashes a string using BLAKE2s.
### Parameters
1. `data`: `string` The data to hash.
1. `key?`: `string` An optional key up to 32 bytes.
### Returns
1. `string` The hash.

## `blake2b(data [, key])`
Hashes a string using BLAKE2b.
### Parameters
1. `data`: `string` The data to hash.
1. `key?`: `string` An optional key up to 64 bytes.
### Returns
1. `string` The hash.

## `sigPrivkey()`
Generates a new Ed25519 private key.
### Returns
1. `string` The private key.

## `sigPubkey([privkey])`
Calculates the public key to a given private key or the computer's unique embedded key.
### Parameters
1. `privkey?`: `string` An Ed25519 private key.
### Returns
1. `string` The public key.

## `sign(data [, privkey])`
Digitally signs the provided data using Ed25519 with the provided private key or the computer's unique embedded key.
### Parameters
1. `data`: `string` The data to sign.
1. `privkey?`: `string` An Ed25519 private key.
### Returns
1. `string` The signature.

## `verify(data, pubkey, signature)`
Verifies an Ed25519 signature.
### Parameters
1. `data`: `string` The data to verify.
1. `pubkey`: `string` An Ed25519 public key.
1. `signature`: `string` An Ed25519 signature.
### Returns
1. `boolean` Whether the signature is valid.

## `dhPrivkey()`
Generates a new X25519 private key.
### Returns
1. `string` The private key.

## `dhPubkey([privkey])`
Calculates the public key to a given private key or the computer's unique embedded key.
### Parameters
1. `privkey?`: `string` An X25519 private key.
### Returns
1. `string` The public key.

## `agree(pubkey [, privkey])`
Calculates the X25519 shared secret between a public key and a given private key or the computer's unique embedded key.
### Parameters
1. `pubkey`: `string` An X25519 public key.
1. `privkey?`: `string` An X25519 private key.
### Returns
1. `string` The public key.

## `encrypt(data, key, nonce [, aad])`
Encrypts a given data with ChaCha20-Poly1305.
### Parameters
1. `data`: `string` The data to encrypt.
1. `key`: `string` A 32-byte key.
1. `nonce`: `string` A 12-byte nonce.
1. `aad?`: `string` Optional additional associated data.
### Returns
1. `string` The encrypted data. 16 bytes longer than `data`.

## `decrypt(data, key, nonce [, aad])`
Decrypts a given data with ChaCha20-Poly1305.
### Parameters
1. `data`: `string` The data to decrypt.
1. `key`: `string` A 32-byte key.
1. `nonce`: `string` A 12-byte nonce.
1. `aad?`: `string` Optional additional associated data.
### Returns
1. `string?` The decrypted data or `nil` if the decryption failed. 16 bytes shorter than `data`.