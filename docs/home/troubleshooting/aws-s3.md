# Problems with S3

## Storage service

The storage service is the only ODM component that reads and writes S3. To read its log, from both its containers,
`storage` and `rclone`:

```shell
kubectl logs -n <namespace> deployment/<release>-odm-storage --all-containers
```

- The log shows S3 denying access to a file. An import or download answers 404, an upload 500. This indicates an
  issue with:

    - Access to S3.

    - Access to the KMS key (if the KMS key is used for encrypting data in the s3 bucket).

    - KMS key is not specified in the bucket's storage under `genestack.storage.storages.s3`, in `storage.secretFiles`
      of the Helm chart (if the KMS key is used for encrypting data in the s3 bucket). The chart's
      `examples/s3-bucket-sse-kms.yaml` shows the settings.

- Imports, uploads and downloads answer 503. The storage service, its rclone container or S3 is unavailable, or the
  storage service did not answer within 120 s. Check that the storage Pod is ready, then read its log.

- An import answers 400 naming a bucket. No storage under `genestack.storage.storages.s3` covers it. Add one named
  after the bucket, or `"[*]"` for every bucket without its own: Spring drops a bare `*` from a map key. Then restart
  the storage service, which reads its storages at start. A file whose storage was removed answers 400 too.
