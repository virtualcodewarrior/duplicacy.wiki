Duplicacy currently supports local file storage, SFTP, and many cloud storage providers.

<details> <summary>Local disk</summary>

```
Storage URL:  /path/to/storage (on Linux or Mac OS X)
              C:\path\to\storage (on Windows)
```
</details>

<details> <summary>SFTP</summary>

```
Storage URL:  sftp://username@server/path/to/storage (path relative to the home directory)
              sftp://username@server//path/to/storage (absolute path)
```

Login methods include password authentication and public key authentication.  Due to a limitation of the underlying Go SSH library, the key pair for public key authentication must be generated without a passphrase.  To work with a key that has a passphrase, you can set up SSH agent forwarding which is also supported by Duplicacy.

</details>

<details> <summary>Dropbox</summary>

```
Storage URL:  dropbox://path/to/storage
```

For Duplicacy to access your Dropbox storage, you must provide an access token that can be obtained in one of two ways:

* Create your own app on the [Dropbox Developer](https://www.dropbox.com/developers) page, and then generate the [access token](https://blogs.dropbox.com/developers/2014/05/generate-an-access-token-for-your-own-account/)

* Or authorize Duplicacy to access its app folder inside your Dropbox (following [this link](https://dl.dropboxusercontent.com/u/95866350/start_dropbox_token.html)), and Dropbox will generate the access token (which is not visible to us, as the redirect page showing the token is merely a static html hosted by Dropbox)

Dropbox has two advantages over other cloud providers.  First, if you are already a paid user then to use the unused space as the backup storage is basically free.  Second, unlike other providers Dropbox does not charge bandwidth or API usage fees.

</details>

<details> <summary>Amazon S3</summary>

```
Storage URL:  s3://amazon.com/bucket/path/to/storage (default region is us-east-1)
              s3://region@amazon.com/bucket/path/to/storage (other regions must be specified)
```

You'll need to input an access key and a secret key to access your Amazon S3 storage.

Minio-based S3 compatiable storages are also supported by using the `minio` or `minios` backends:
```
Storage URL:  minio://region@host/bucket/path/to/storage (without TLS)
Storage URL:  minios://region@host/bucket/path/to/storage (with TLS)
```

There is another backend that works with S3 compatible storage providers that require V2 signing:
```
Storage URL:  s3c://region@host/bucket/path/to/storage
```

</details>

<details>  <summary>Wasabi</summary>

```
Storage URL: s3://us-east-1@s3.wasabisys.com/bucket/path/to/storage
```

[Wasabi](https://wasabi.com) is a relatively new cloud storage service providing a S3-compatible API.  It is well-suited for storing backups, because it is much cheaper than Amazon S3 with a storage cost of $0.0039/GB/month (see note below) and a download fee of $0.04/GB, and no additional charges on API calls.

### S3 and Billing

Wasabi's billing model differs from Amazon's in that any object created incurs charges for 90 days of storage, even if the object is deleted earlier than that, and then the monthly rate thereafter.

As part of the [process for purging data which is no longer needed](https://github.com/gilbertchen/duplicacy/wiki/Lock-Free-Deduplication#two-step-fossil-collection), Duplicacy renames objects.  Because S3 does not support renaming objects, Duplicacy does the equivalent by using S3's copy operation to create a second object with the new name then deleting the one with the old name.  S3-style renaming with Wasabi will incur additional charges during fossilization becasue of the additional objects it creates.  For example, if a new 1 GB file is backed up in chunks on day 1, the initial storage will incur fees of at least $0.0117 (three months at $0.0039 each).  If the file goes away and all snapshots that contained it are pruned on day 50, renaming the chunks will create an additional 1 GB of objects with a newly-started 90-day clock at a cost of $0.0117.


### Snapshot Pruning

Wasabi's 90-day minimum for stored data means there is no financial incentive to reduce utilization through early pruning of snapshots.  Because of this, the strategy shown in the documentation for the [`prune`](https://github.com/gilbertchen/duplicacy/wiki/prune) command can be shortened to the following without incurring additional charges:

```
                                  # Keep all snapshots younger than 90 days by doing nothing
$ duplicacy prune -keep 7:90      # Keep 1 snapshot every 7 days for snapshots older than 90 days
$ duplicacy prune -keep 30:180    # Keep 1 snapshot every 30 days for snapshots older than 180 days
$ duplicacy prune -keep 0:360     # Keep no snapshots older than 360 days
```

</details>

<details>  <summary>DigitalOcean Spaces</summary>

```
Storage URL: s3://nyc3@nyc3.digitaloceanspaces.com/bucket/path/to/storage
```

[DigitalOcean Spaces](https://www.digitalocean.com/products/spaces/) is a s3-compatible cloud storage provided by DigitalOcean.  The storage cost starts at $5 per month for 250GB and $0.02 for each additional GB.  DigitalOcean Spaces has the lowest bandwidth cost (1TB free per account and $0.01/GB additionally) among those who charge bandwidth fees.  There are no API charges which further lowers the overall cost.

Here is a tutorial on how to set up Duplicacy to work with DigitalOcean Spaces: https://www.digitalocean.com/community/tutorials/manage-backups-cloud-duplicacy
</details>


<details>  <summary>Google Cloud Storage</summary>

```
Storage URL:  gcs://bucket/path/to/storage
```

Starting from version 2.0.0, a new Google Cloud Storage backend is added which is implemented using the [official Google client library](https://godoc.org/cloud.google.com/go/storage).  You must first obtain a credential file by [authorizing](https://duplicacy.com/gcp_start) Duplicacy to access your Google Cloud Storage account or by [downloading](https://console.cloud.google.com/projectselector/iam-admin/serviceaccounts) a service account credential file.

You can also use the s3 protocol to access Google Cloud Storage.  To do this, you must enable the [s3 interoperability](https://cloud.google.com/storage/docs/migrating#migration-simple) in your Google Cloud Storage settings and set the storage url as `s3://storage.googleapis.com/bucket/path/to/storage`.

</details>

<details> <summary>Microsoft Azure</summary>

```
Storage URL:  azure://account/container
```

You'll need to input the access key once prompted.

</details>

<details> <summary>Backblaze B2</summary>

```
Storage URL: b2://bucket
```

You'll need to input the account id and application key.

Backblaze's B2 storage is one of the least expensive (at 0.5 cent per GB per month, with a download fee of 2 cents per GB, plus additional charges for API calls).

Please note that if you back up multiple repositories to the same bucket, the [lifecyle rules](https://www.backblaze.com/b2/docs/lifecycle_rules.html) of the bucket is recommended to be set to `Keep all versions of the file` which is the default one.  The `Keep prior versions for this number of days` option will work too if the number of days is more than 7.

</details>

<details> <summary>Google Drive</summary>

```
Storage URL: gcd://path/to/storage
```

To use Google Drive as the storage, you first need to download a token file from https://duplicacy.com/gcd_start by authorizing Duplicacy to access your Google Drive, and then enter the path to this token file to Duplicacy when prompted.

</details>

<details> <summary>Microsoft OneDrive</summary>

```
Storage URL: one://path/to/storage
```

To use Microsoft OneDrive as the storage, you first need to download a token file from https://duplicacy.com/one_start by authorizing Duplicacy to access your OneDrive, and then enter the path to this token file to Duplicacy when prompted.

</details>

<details> <summary>Hubic</summary>

```
Storage URL: hubic://path/to/storage
```

To use Hubic as the storage, you first need to download a token file from https://duplicacy.com/hubic_start by authorizing Duplicacy to access your Hubic drive, and then enter the path to this token file to Duplicacy when prompted.

Hubic offers the most free space (25GB) of all major cloud providers and there is no bandwidth charge (same as Google Drive and OneDrive), so it may be worth a try.

</details>
