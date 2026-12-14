# AsCloud API

AsCloud turns a ZIP archive of a static website into a versioned release on AWS. Each release gets its own S3 prefix, so a site owner can roll back to a previous release without uploading the files again.

**Status** — Work in progress. The Go API and deployment worker cover uploads, release history and rollback. The tests below use local fixtures and do not require an AWS account.

## Follow a deployment

1. The [HTTP API](internal/transport/http/router/v1/hosting/routes.go) creates a site and issues a presigned upload URL. The client sends the ZIP directly to S3.
2. When the client [completes the upload](internal/modules/hosting/usecase/complete_upload.go), the API checks the object size and queues a deployment through SQS.
3. The [Lambda worker](cmd/worker/handler.go) processes the message. The [deployer](internal/modules/hosting/usecase/deployer_deploy.go) validates the archive, writes the files under the release prefix and updates the site's current release in DynamoDB.
4. The [rollback handler](internal/modules/hosting/usecase/dashboard.go) checks that the release belongs to the site before updating the CloudFront KeyValueStore mapping when that integration is configured.

## Run the focused tests

Use the Go version in [go.mod](go.mod) or newer.

```sh
go test ./internal/modules/hosting/usecase/zipsec -count=1
go test ./internal/modules/hosting/usecase ./cmd/worker -count=1
```

Start with the [successful deployment test](internal/modules/hosting/usecase/deployer_success_test.go) and the [worker retry tests](cmd/worker/handler_test.go). The [architecture guide](docs/core/ARCHITECTURE.md) describes the AWS design in Indonesian.
