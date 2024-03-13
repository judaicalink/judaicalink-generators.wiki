# Generate Hash from UUID

gist: [generate_hash_UUID](https://gist.github.com/bsesic/fdebb46928a68d87ae81b6967cd8e1d0)

This function generates a hash form a given string.

We use the pref_label for the string.

1. The string is hashed.
2. The hash generates a uuid, based on the SHA-256 algorithm.

The UUID is used for no-ascii uris (Hebrew, Russian, etc.).

