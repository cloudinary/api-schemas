# Changelog

## 0.7.14 (2026-12-10)


### Features

* **media-generation:** Add the nano-banana-3 and nano-banana-3-edit models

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

* **media-generation:** Add the gpt-image-2.6-flare and gpt-image-2.6-sunburst models
* **media-generation:** Add the mai-image family with the mai-image-2.7 and mai-image-2.7-flash models
* **media-generation:** Add the nano-banana-2.1 and nano-banana-2.1-edit models
* **media-generation:** Move the gpt-image family onto GPT Image 2.6


### Bug Fixes

* **media-generation:** Document provider failures as 504 and drop the unused 502

## 0.7.11 (2026-11-23)


### Features

* Add batch_id and poll:// notification_url to api and asset-management
* **backups:** Delete every backup version with all=true, in the background with async=true
* **people:** List the people recognized in an asset
* **resources:** Return created_by and uploaded_by on get resource
* **search:** Return and filter by provenance and image_analysis.hdr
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

* **asset-management:** Add support for updateAssetsTags, updateAssetsContext, and updateAssetsMetadata

## 0.7.4 (2026-07-22)


### Features

* **media-generation:** Add `generate_image_from_images`
