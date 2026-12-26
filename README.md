# airbyte-connectors

Custom [Airbyte](https://airbyte.com/) source connectors, written in Python with the Airbyte CDK. Each connector is built into its own Docker image that an Airbyte instance can run.

## What it does

| Connector | Streams | Sync modes |
| --- | --- | --- |
| `connectors/bitbucket-source` | `repositories`, `pull_requests`, `commits`, `deployments`, `workspace_users` | Incremental for `pull_requests`, `commits` and `deployments`; full refresh for the rest |
| `connectors/aws-amplify-source` | `apps`, `branches`, `jobs` | Full refresh |

## Run it locally

The simplest way is Docker, from the repo root. The build argument picks the connector:

```bash
docker build --build-arg CONNECTOR_PATH=connectors/bitbucket-source -t bitbucket-source .

docker run --rm bitbucket-source spec
docker run --rm -v "$PWD/secrets:/secrets" bitbucket-source check --config /secrets/config.json
docker run --rm -v "$PWD/secrets:/secrets" bitbucket-source discover --config /secrets/config.json
docker run --rm -v "$PWD/secrets:/secrets" bitbucket-source read --config /secrets/config.json --catalog /secrets/catalog.json
```

Create `secrets/config.json` and `secrets/catalog.json` yourself. The catalog is an Airbyte configured catalog that lists the streams to read. `secrets` is in `.gitignore`: never commit credentials to this public repo.

Without Docker, use a Python version that `airbyte-cdk` 7.4.1 supports:

```bash
cd connectors/bitbucket-source
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
python main.py spec
```

## Configuration

The full list of options is in each connector's `spec.yaml`.

Bitbucket (`source_bitbucket/spec.yaml`):

```json
{
  "workspace": "my-workspace",
  "email": "user@example.com",
  "api_token": "<api token>",
  "start_date": "2024-01-01T00:00:00Z"
}
```

AWS Amplify (`source_aws_amplify/spec.yaml`), with access keys:

```json
{
  "region": "us-east-1",
  "auth_type": {
    "type": "auth_type_credentials",
    "access_key_id": "<access key id>",
    "secret_access_key": "<secret access key>"
  }
}
```

To assume an IAM role instead, set `type` to `auth_type_role` and pass the role ARN in `assume_role`. The access keys are then optional; without them the default AWS credentials chain is used.

## Test

There is no automated test suite. Use `check`, `discover` and `read` against a real account, as above. [`TESTING.md`](TESTING.md) has more example commands for the Bitbucket connector.

## Deploy

A push to `master` runs `.github/workflows/cd.yml`. It builds every directory under `connectors/` for `linux/amd64` and `linux/arm64` and pushes each image to Docker Hub, tagged `latest` and with the workflow run number. There is no pull request check, so build the image locally before you merge.

## Layout

```
Dockerfile                       one image definition for all connectors
connectors/<name>/main.py        entry point
connectors/<name>/source_<name>/
  spec.yaml                      configuration options
  source.py                      connection check and stream list
  streams.py                     API calls, pagination, incremental logic
  schemas/                       one JSON schema per stream
```

To add a connector, create a new directory under `connectors/` with a `main.py` and a `requirements.txt`. The workflow picks it up without changes.

## Good to know

- Incremental Bitbucket streams use the field `cursor_at`, which the connector adds to each record. Filtering by date happens in the connector, not in the Bitbucket API.
- The Bitbucket connector currently ignores the `repositories` and `page_size` options from its spec: it always reads every repository in the workspace.
- `TESTING.md` mentions `test_connector.py` and `integration_tests/catalog.json`. Neither file is in the repo.
