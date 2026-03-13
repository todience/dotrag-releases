# dotrag Format Spec

The current writer emits archive format `1.0`.

Archive format `1.0` uses a fixed 512-byte header followed by:

1. a zstd-compressed JSON manifest
2. a zstd-compressed JSON blob index
3. a zstd-compressed float32 embedding table
4. a concatenated zstd-compressed blob section containing original file bytes

The manifest stores archive metadata plus per-file metadata, but does not store
embedding arrays inline. Embeddings are stored in the dedicated embedding-table
section so large archives do not balloon from JSON float serialization.

The header records:

- major and minor format version
- manifest offset, length, and codec
- blob index offset, length, and codec
- embedding table offset, length, and codec
- blob payload offset and length
- file count
- embedding dimensions and model id
- content hash
- created timestamp
- metadata mode

This is the current development format. It keeps embeddings out of the manifest
and stores them in the dedicated embedding-table section to avoid JSON float
expansion.
