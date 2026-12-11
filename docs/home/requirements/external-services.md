# External Services

- As a storage solution for the source data ODM supports [S3](https://en.wikipedia.org/wiki/Amazon_S3) and any Distribute File System that can be represented in Kubernetes as a StorageClass with RWM attribute. e.g. ([NFS](https://en.wikipedia.org/wiki/Network_File_System), [EFS](https://en.wikipedia.org/wiki/Amazon_Elastic_File_System))
- For notifications and secure tokens distribution SMTP service is required.
- For SSO (Single Sign-On) functionality an Identity Provider is required.
- For Harmonise, its run Pods need outbound HTTPS from the cluster to the LLM providers Curators use: by default `api.anthropic.com` and `api.openai.com`, and the base URL of any provider added in ODM. See [Harmonise deployment](../harmonise/deployment.md#egress-to-the-llm-providers).
- For Harmonise, runs read study files through ODM's storage service, from the S3 buckets its storages cover, with those storages' credentials. Run Pods need no S3 endpoint or credentials of their own. See [Harmonise deployment](../harmonise/deployment.md#storage-for-run-pods).
