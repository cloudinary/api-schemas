# Changelog

## 0.7.15 (2026-12-10)


### Features

* **media-generation:** Add the nano-banana-3 and nano-banana-3-edit models

## 0.7.14 (2026-12-10)


### Features

* **metadata-fields:** Add support for permanent delete and short replies in datasource writes
* **triggers:** Add support for the collection_assets_changed and collection_status_changed events

## 0.7.13 (2026-12-10)


### Features

* **media-generation:** Add the model.options.background option for transparent output
* **media-generation:** Make nano-banana-2.1 the default and the nano-banana premium model


### Bug Fixes

* **media-generation:** List reference image caps per model id
* **media-generation:** Mark gpt-image-1-mini deprecated, served by gpt-image-2.6-flare
* **media-generation:** Return 402 with quota_error when credits run out

## 0.7.12 (2026-12-03)


### Features

* **api:** Add support for the Video and Analyze APIs
* **media-generation:** Add the gpt-image-2.6-flare and gpt-image-2.6-sunburst models
* **media-generation:** Add the mai-image family with the mai-image-2.7 and mai-image-2.7-flash models
* **media-generation:** Add the nano-banana-2.1 and nano-banana-2.1-edit models
* **media-generation:** Move the gpt-image family onto GPT Image 2.6


### Bug Fixes

* **analysis:** Exclude the notification callback from generated clients
* **media-generation:** Document provider failures as 504 and drop the unused 502

## 0.7.11 (2026-11-23)


### Features

* Add batch_id and poll:// notification_url to api and asset-management
* **backups:** Delete every backup version with all=true, in the background with async=true
* **media-sources:** Add the Media Sources API
* **people:** List the people recognized in an asset
* **resources:** Return created_by and uploaded_by on get resource
* **search:** Return and filter by provenance and image_analysis.hdr
* **triggers:** Add poll delivery to notification triggers
* **upload:** Add ai_generated to declare an AI-generated asset


### Bug Fixes

* **resources:** Use the repeated form for asset_ids, public_ids and external_ids
* **search:** Return one identity in created_by and uploaded_by

## 0.7.10 (2026-11-13)


### Features

* Add the Image to Video API to the api and asset-management

## 0.7.9 (2026-11-05)


### Features

* **collections:** Add Collections API

## 0.7.8 (2026-10-22)


### Features

* **media-generation:** Add the flux-3 and flux-3-edit models


### Bug Fixes

* **media-generation:** Rewrite descriptions and examples for AI agents

## 0.7.7 (2026-09-29)


### Features

* **media-generation:** Add notices array to response envelopes
* **media-generation:** Raise the prompt maxLength to 16384 characters


### Bug Fixes

* **media-generation:** Report none instead of unmapped for id-only model family and tier

## 0.7.6 (2026-09-24)


### Features

* **media-generation:** Add 26 models
* **media-generation:** Add the auto model-selection form

## 0.7.5 (2026-08-11)


### Features

* **api:** Add support for updateAssetsTags, updateAssetsContext, and updateAssetsMetadata

## 0.7.4 (2026-07-22)


### Features

* **media-generation:** Add `generate_image_from_images`

## 0.7.3 (2026-07-14)


### Changed

* **MCP:** Disable `createInitialBackup`, `listInitialBackups`, `getInitialBackup`, and `concat` from MCP tool generation (`disabled: true`).

## 0.7.2 (2026-07-05)



## 0.7.1 (2026-06-16)


### Added

* **Metadata Fields:** `group` property (`string | null`) for organizing fields into collapsible UI sections.

## 0.7.0 (2026-06-14)


### Fixed

* **Search:** `format`, `width`, `height`, `aspect_ratio`, and `pixels` declared nullable (`[type, 'null']`) in `search_response` to match actual API output for raw and audio assets.
* **Search:** `access_mode` declared nullable in `search_response`; added to the compat overlay for list endpoints.

## 0.6.0 (2026-06-09)


### Added

* **Upload:** New `POST /v1_1/{cloud}/asset/download` endpoint (`downloadAssetByAssetId`) — downloads an asset identified by stable `asset_id` instead of the `resource_type/type/public_id` triplet.


### Changed

* **Upload:** Extended `X-Upload-Total-Parts` description to document that it may be omitted on non-terminal chunks once the session total is established; tightened `X-Upload-Part-Number` and `Content-Range` descriptions to match the explicit-order semantics.

## 0.5.5 (2026-05-28)


### Added

* **Metadata Rules:** `activate_values` field on a rule's `result` to restrict which datasource option ids are active (accepts `"all"` or `{external_ids, mode}`).
* **Metadata Rules:** `set_mandatory` boolean on a rule's `result` to toggle field mandatoriness.


### Deprecated

* **Metadata Rules:** `enable` action on a rule's `result` — use `disable: false` instead.


### Fixed

* **Metadata Rules:** `apply_value.mode` enum corrected from `[default, force]` to `[default, override, append]` to match the API.
* **Folders:** `create_folder_response` now returns the full `folder` shape (previously only `path` and `name`).

## 0.5.4 (2026-05-28)


### Added

* **Metadata Rules:** `disable` and `hide` boolean fields on a rule's `result`.
* **Metadata Fields:** `hidden_ui` and `excluded_from_search` boolean properties on `restrictions`.

## 0.5.3 (2026-05-25)


### Added

* **Metadata Fields:** `alphabetically_sorted` boolean on metadata fields, enabling case-insensitive alphabetical ordering of datasource options.
* **Search:** `key` label is now required on each `aggregate` range item so buckets carry stable names in the response.


### Changed

* **Search:** `max_results` accepts `0` for aggregation-only queries (previously minimum was `1`).

## 0.5.2 (2026-05-18)



## 0.5.1 (2026-05-07)


### Added

* **Initial Backup:** New `POST /initial_backup` and `GET /initial_backup` endpoints to initiate and list initial backup operations.
* **Upload:** New `POST /v1_1/{cloud}/video/concat` endpoint that remuxes an ordered list of video-segment URLs (up to 256) into a single MP4.
* **Upload:** `X-Upload-Part-Number` and `X-Upload-Total-Parts` headers on `/upload_chunked` for uploading parts of uneven size with client-supplied order.


### Changed

* **Upload:** `Content-Range` on `/upload_chunked` is now optional (required only in the default uniform-size flow).

## 0.5.0 (2026-04-20)


### Added

* **Request Bodies:** Missing `description` fields on all `requestBody` definitions across APIs.
* **Shared Components:** Extract `direction_enum`, `state_enum`, `tags_response`, `context_response`, `context_full_response`, `coordinates_response`, and `faces_response` for reuse.
* **Upload:** Consolidate upload parameters into `upload_base_parameters` and `upload_serializable_input` for consistent reuse across `upload` and `explicit` endpoints.
* **Upload Mappings:** Operation-level response examples for create/update/delete/replace endpoints.
* **MCP:** Add `idempotentHint: true` to all `readOnlyHint` operations (including `download-asset-backup`, `test-trigger`).
* **Guidelines:** Expand `open_api_guidelines` with MCP hints, metadata types, build workflow, drift detection, and backward compatibility overlay documentation.


### Changed

* **Audit Reports:** Align response schema property names with backend presenter (`report_id` → `id`, `filter_params` → `params`).
* **Metadata Fields:** Move `required: [type, label]` from the shared `metadata_field` component into the create request body via `allOf`, so the component can be reused for responses and updates.
* **Upload Presets:** `upload_preset_summary.settings` now accepts `oneOf [string, boolean]` to match actual API response types.
* **Folders Search:** `expression` restricted to string-only and `sort_by` to object array, matching backend behavior.
* **Overlay:** Update overlay JSONPath for the new `upload_parameters` wrapper.


### Fixed

* **Speakeasy:** Deduplicate inline enums, remove `contentMediaType`, fix `globals.parameters` null value.
* **Speakeasy:** Flatten `delivery_type_all` path parameter to a single string enum (`delivery_type_all_enum`) so `getResourceByPublicId`, `updateResourceByPublicId`, and `deleteResourcesByPublicId` are no longer skipped by the SDK generator. The `anyOf` variant is retained for request bodies and query parameters.
* **Compat Overlay:** Remove stale `signature_parameters` section.

## 0.4.0 (2026-02-23)


### Added

* **People API:** New endpoints for listing, getting, and updating recognized people (`GET /people`, `GET /people/{id}`, `PUT /people/{id}`).
* **Folder Roles:** New endpoints for managing folder permissions (`GET /folder_operations/invite/{folder_id}`, `POST /folder_operations/invite/{folder_id}`).
* **Triggers:** New `test` endpoint (`POST /triggers/{id}/test`) to verify trigger filters.
* **Upload API:** `animated`, `duration`, `resource_subtype`, `substatus`, and `related_assets` fields to resource responses.
* **Components:** `principal_type`, `folder_role`, `folder_role_assignment`, `permitted_role`, and `success_response` schemas.


### Changed

* **Uploads API:** Delete response description to include "not found" case.
* **Transformations:** `width` and `height` to accept strings (for variable references like `$w`).
* **Search:** `status` enum to include `deleted` and `pending`.


### Fixed

* **Metadata Fields:** `420` response code for concurrent updates.

## 0.3.6 (2025-11-30)


### Fixed

* **Streaming Profiles:** Fix display name in schema.

## 0.3.5 (2025-11-18)


### Added

* **Tools:** Add tool annotations.
* **Provisioning:** Add provisioning API key as an actor.


### Changed

* **MCP:** Drop bloated MCP descriptions.


### Fixed

* **Access Control:** Fix access_control specs.

## 0.3.4 (2025-09-04)


### Fixed

* **Upload:** Fix `access_control` parameter definition.

## 0.3.3 (2025-09-04)


### Changed

* **Documentation:** Improve method descriptions.


### Fixed

* **Search:** Fix `sort_by` value schema.

## 0.3.2 (2025-08-24)


### Added

* **Derived Resources:** Add endpoint to delete derived resources.


### Fixed

* **Linting:** Fix linter issues.
* **Upload:** Fix upload validation.

## 0.3.1 (2025-07-17)


### Added

* **Upload:** Add support for `translate` in `auto_transcription`.
* **Upload Presets:** Add whitelisted params.


### Changed

* **Parameters:** Align shared parameter names and extract parameters.
* **Upload:** Restore `upload_no_resource_type`.


### Deprecated

* **Upload:** Deprecate `callback` parameter.


### Fixed

* **Restore:** Fix OpenAPI restore examples.

## 0.3.0 (2025-06-19)


### Added

* **Auth:** Add `oauth2` support.

## 0.2.5 (2025-06-15)


### Changed

* **Modules:** Rename modules.

## 0.2.4 (2025-06-12)


### Fixed

* **Schema:** Fix schema definition bugs.

## 0.2.3 (2025-06-12)


### Changed

* **MCP:** Keep only `upload-asset` MCP tool.
* **Documentation:** Add examples.

## 0.2.2 (2025-06-10)


### Added

* **Metadata:** Add support for structured metadata module.

## 0.2.1 (2025-06-09)


### Fixed

* **Schema:** Fix schema bug.

## 0.2.0 (2025-06-09)


### Added

* **MCP:** Add MCP descriptions.
* **MCP:** Support uploading local files.
* **MCP:** Enable upload and search in MCP.
