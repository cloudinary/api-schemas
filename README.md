# Cloudinary API Schemas

Public OpenAPI schemas for Cloudinary's APIs. One directory per API, one `schema.yml` per directory.

## Fetching a schema

| What | URL |
|---|---|
| Index of all schema directories | `https://cloudinary.github.io/api-schemas/schemas.yml` |
| A schema | `https://cloudinary.github.io/api-schemas/<directory>/schema.yml` |
| Its version history, where present | `https://cloudinary.github.io/api-schemas/<directory>/CHANGELOG.md` |

Example:

```sh
curl https://cloudinary.github.io/api-schemas/asset-management/schema.yml
```

`schemas.yml` is the source of truth for which schemas exist. Read it rather than hard-coding the list below.

## Where endpoints live

Everything is served from `api.cloudinary.com`. The first path segment is the API version, the next ones select the product area and the product environment (`{cloud_name}`) or account (`{account_id}`).

```
api.cloudinary.com
├── /v1_1/{cloud_name}/...                          assets, upload, folders, metadata, environment settings
├── /v1_1/provisioning/accounts/{account_id}/...    sub-accounts, users, user groups
└── /v2
    ├── /accounts/{account_id}/permissions/...      roles, policies
    ├── /asset_management/{cloud_name}/...          collections
    ├── /analysis/{cloud_name}/...                  content analysis
    ├── /generate/{cloud_name}/...                  image generation
    ├── /notifications/{cloud_name}/...             notifications
    └── /video/{cloud_name}/...                     live streams, image to video, video analysis, canvas, elements
```

Schemas that declare a `{region}` server also accept the regional hosts `api-eu.cloudinary.com` and `api-ap.cloudinary.com`.

## Schemas

| Directory | API | Use it for | Endpoints |
|---|---|---|---|
| `api` | Cloudinary API v1.1 | Core Cloudinary functionality in one schema: uploads, asset management, metadata, transformations, streaming profiles, search. | `api.cloudinary.com/v1_1/{cloud_name}/...`, plus `/v2` areas |
| `asset-management` | Asset Management API | Uploading, retrieving, and managing images, videos, and raw files. | `api.cloudinary.com/v1_1/{cloud_name}/...` |
| `environment-config` | Environment Config API | Product environment configuration: upload presets, streaming profiles, and other settings. | `api.cloudinary.com/v1_1/{cloud_name}/...` |
| `structured-metadata` | Structured Metadata API | Structured metadata fields and rules. | `api.cloudinary.com/v1_1/{cloud_name}/metadata_fields`, `.../metadata_rules` |
| `analysis` | Analyze API _(Beta)_ | Running and retrieving content analysis, including AI-powered analysis. | `api.cloudinary.com/v2/analysis/{cloud_name}/analyze/...` |
| `permissions` | Account Permissions API | User permissions, roles, and access controls. | `api.cloudinary.com/v2/accounts/{account_id}/permissions/...` |
| `provisioning` | Account Provisioning API | Provisioning and managing account resources. | `api.cloudinary.com/v1_1/provisioning/accounts/{account_id}/...` |
| `video` | Video API | Video Live Streaming, Image to Video, AI Video Analysis, and Video Canvas combined in one schema. | `api.cloudinary.com/v2/video/{cloud_name}/...` |
| `video-live-streaming` | Video Live Streaming | Live broadcasts and stream management. | `api.cloudinary.com/v2/video/{cloud_name}/live_streams` |
| `image-to-video` | Image to Video API _(Beta)_ | Generating a video from a source image and a text prompt; managing reusable prompts. | `api.cloudinary.com/v2/video/{cloud_name}/image_to_video/...` |
| `ai-video-analysis` | AI Video Analysis API _(Beta)_ | Timestamped, natural-language transcriptions of what is on screen in a stored video, produced by asynchronous jobs. | `api.cloudinary.com/v2/video/{cloud_name}/ai_video_analysis` |
| `video-canvas` | Video Canvas API | Applets: node-based video transformation pipelines that compile into named transformations. | `api.cloudinary.com/v2/video/{cloud_name}/video_canvas/applets` |
| `video-elements` | Video Elements API | The elements attached to a video: poster, transcripts and their translations, visual transcript, chapters. | `api.cloudinary.com/v2/video/{cloud_name}/elements/...` |
| `media-generation` | Image Generation API | Generating images from text prompts across several AI model families. | `api.cloudinary.com/v2/generate/{cloud_name}/...` |
| `collections` | Collections API | Manual and dynamic collections of assets, and sharing them through public pages. | `api.cloudinary.com/v2/asset_management/{cloud_name}/collections` |
| `notifications` | Notifications API | Retrieving buffered notifications for a product environment over long-poll or WebSocket, and acknowledging them. | `api.cloudinary.com/v2/notifications/{cloud_name}/messages` |

The Endpoints column shows where most of each API's operations sit, not every path. Exact paths, servers, and authentication are defined in each schema.

## Browsing

- [Interactive documentation](https://cloudinary.github.io/api-schemas/index.html): read any schema in the browser.
- [MCP Operations Viewer](https://cloudinary.github.io/api-schemas/mcp-operations-viewer.html): list each operation's MCP tool name, scopes, and description, with filtering and CSV export.

## Contributing

1. Create or update `<directory>/schema.yml`.
2. For a new schema, add the directory to `schemas.yml` and a row to the table above.
3. Open a pull request.

## License

[MIT](LICENSE)
