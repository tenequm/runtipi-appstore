# Versity S3 Gateway

S3-compatible object storage on an ordinary directory. Each bucket is a folder, each
object is a file, and any S3 client works against it.

## Using it

- **Endpoint:** the Public URL you set. Use path-style addressing and the region
  `us-east-1`.
- **Web UI:** `<Public URL>/ui`. Sign in with the root keys to manage buckets and users.
- **Users:** keep the root keys for administration and create one user per application,
  in the web UI or with the bundled CLI (`versitygw admin create-user`). A user with the
  role `user` sees only the buckets it owns or was granted.

## Storage

- Objects live in `data/s3` and accounts in `data/iam`, both under the app's data folder.
  The account file is plain text, so protect that folder.
- Bucket ACLs, policies, ETags and checksums are stored as extended attributes. The
  filesystem must support them, and **a backup or copy must keep them** (`rsync -X`,
  `tar --xattrs`). Runtipi's own app backup does not: for data you care about, back up
  through the S3 API, or mount your own folders over `/data` and `/iam` with a user
  config override.
- Writes are flushed to disk before they are acknowledged (`VGW_FSYNC`).
