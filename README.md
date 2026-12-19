# Frith

Frith — a minimal self-hosted image/media server. Go stdlib-only, single binary, serve + token-authenticated upload.

![CI](https://github.com/vloeibaarglas/Frith/actions/workflows/ci.yml/badge.svg)
![Release](https://img.shields.io/github/v/release/vloeibaarglas/Frith)
![Go](https://img.shields.io/badge/Go-1.24-blue)
![License](https://img.shields.io/github/license/vloeibaarglas/Frith)

## Quick start

```bash
# Docker
git clone https://github.com/vloeibaarglas/Frith
cd frith
cp .env.example .env        # set UPLOAD_TOKEN
docker compose up -d

# or a prebuilt binary
UPLOAD_TOKEN='secret' ./frith -data ./uploads

# or from source
go build -o frith ./cmd/frith
```

## Configuration

Everything is configurable via env vars or flags (flags win).

| Env            | Flag       | Default          | Meaning                                    |
|----------------|------------|------------------|--------------------------------------------|
| `UPLOAD_ADDR`  | `-addr`    | `:8080`          | Listen address                             |
| `UPLOAD_DIR`   | `-data`    | `./uploads`      | Where files are stored                     |
| `UPLOAD_TOKEN` | —          | *required*       | Comma-separated upload keys                |
| `PUBLIC_URL`   | `-url-base`| request host     | Base URL used in upload responses          |
| `UPLOAD_PATH`  | `-path`    | `/`              | URL prefix files are served under (e.g. `/u`) |
| `UPLOAD_MAX_MB`| `-max-mb`  | `500`            | Max single-file upload size (MB)           |
| `UPLOAD_ALLOW` | `-allow`   | media set        | Comma-separated allow-list of extensions; **empty string = allow all** |
| `UPLOAD_DENY`  | `-deny`    | *none*           | Comma-separated deny-list of extensions    |
| `UPLOAD_LIST`  | `-list`    | `false`          | Enable token-authenticated `GET /api/files` inventory |
| `UPLOAD_ORIGINAL_NAME` | `-original-name` | `false` | Capture & serve original filenames (sidecar metadata) |
| `UPLOAD_PRIVATE` | `-private` | `false` | Honor `X-Private` uploads (stored under `private/`, never publicly served) |

Files are served at `{UPLOAD_PATH}/{name}` (default `/`). A file is accepted when its extension is **not denied** and (if the allow-list is non-empty) **is in the allow-list**.

Default allow-list: `png`, `jpg`, `jpeg`, `gif`, `svg`, `webp`, `avif`, `mp4`, `webm`, `mov`, `m4v`, `pdf`, `html`, `htm`, `txt`, `md`, `json`, `csv`, `css`, `js`, `xml`, `zip`, `gz`, `apk`, `aab`, `apks`, `xapk`. Files without an extension are rejected unless `UPLOAD_ALLOW` is explicitly set to an empty string (allow all).

## API

| Method   | Path                  | Auth   | Purpose                                    |
|----------|-----------------------|--------|--------------------------------------------|
| `GET`    | `/api/healthcheck`    | none   | Liveness probe                             |
| `POST`   | `/api/upload`         | Bearer | Upload one or more files                   |
| `GET`    | `/api/files`          | Bearer | Inventory (`UPLOAD_LIST=true`)             |
| `DELETE` | `/api/files/{name}`   | Bearer | Delete a file and its `.orig` sidecar      |
| `GET`    | `{UPLOAD_PATH}/{name}`| none   | Serve an uploaded file                     |

## Upload

```bash
curl -X POST https://host/api/upload \
  -H "Authorization: Bearer $UPLOAD_TOKEN" \
  -F "file=@photo.png"
# => {"files":[{"url":"https://host/x9F2aB.png"}]}
```

Raw uploads use `?ext=<extension>` (or a recognized `Content-Type`) and send the body directly:

```bash
curl -X POST "https://host/api/upload?ext=png" \
  -H "Authorization: Bearer $UPLOAD_TOKEN" \
  --data-binary @photo.png
```

## List

Enable with `UPLOAD_LIST=true` (or `-list`). The inventory is token-authenticated and returns `name`, `type`, `size`, `date`, and `originalName` when enabled. Private files are hidden unless `?private=1` is passed.

```bash
curl https://host/api/files \
  -H "Authorization: Bearer $UPLOAD_TOKEN"
# => {"files":[{"name":"x9F2aB.png","type":"image/png","size":1234,"date":"..."}]}

curl "https://host/api/files?private=1" \
  -H "Authorization: Bearer $UPLOAD_TOKEN"
```

## Delete

```bash
curl -X DELETE https://host/api/files/<name> \
  -H "Authorization: Bearer $UPLOAD_TOKEN"
# => {"success":true,"name":"<name>"}

# private files
curl -X DELETE "https://host/api/files/<name>?private=1" \
  -H "Authorization: Bearer $UPLOAD_TOKEN"
# => {"success":true,"name":"<name>","private":true}
```

Deletes an uploaded file and its `.orig` sidecar. Requires the same Bearer
token as uploads. Success returns `200` with `{"success":true,...}`; failures
return the HTTP error status with `{"success":false,"error":"..."}` (for
example `404 {"success":false,"error":"file not found"}`). Names containing
path separators or starting with `.` are rejected.

## Private uploads

Set `UPLOAD_PRIVATE=true` (or `-private`) to enable the per-request
`X-Private: true` upload flag. Private files land in `{UPLOAD_DIR}/private/`,
are never served over HTTP, and come back with `"private":true` instead of a
`url` (inventory via `GET /api/files?private=1`). Off by default; when off,
uploads carrying `X-Private` are rejected with `403` rather than silently
stored publicly.

## Deploying

Frith is a plain origin server — put any reverse proxy or CDN in front of it. Its `Cache-Control` headers drive edge caching (30 days for media, `no-store` for HTML), so no cache rules are needed.

## Related

- [Frith Uploader](https://github.com/vloeibaarglas/Frith-Uploader) — Android app for uploading to Frith

## License

[MIT](https://github.com/vloeibaarglas/Frith/blob/main/LICENSE)
