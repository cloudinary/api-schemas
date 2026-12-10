# Changelog

## 1.8.0 (2026-12-10)


### Features

* **media-generation:** Add the nano-banana-3 and nano-banana-3-edit models

## 1.7.0 (2026-12-10)


### Features

* **media-generation:** Add the model.options.background option for transparent output
* **media-generation:** Make nano-banana-2.1 the default and the nano-banana premium model


### Bug Fixes

* **media-generation:** List reference image caps per model id
* **media-generation:** Mark gpt-image-1-mini deprecated, served by gpt-image-2.6-flare
* **media-generation:** Return 402 with quota_error when credits run out

## 1.6.0 (2026-12-03)


### Features

* **media-generation:** Add the gpt-image-2.6-flare and gpt-image-2.6-sunburst models
* **media-generation:** Add the mai-image family with the mai-image-2.7 and mai-image-2.7-flash models
* **media-generation:** Add the nano-banana-2.1 and nano-banana-2.1-edit models
* **media-generation:** Move the gpt-image family onto GPT Image 2.6


### Bug Fixes

* **media-generation:** Document provider failures as 504 and drop the unused 502

## 1.5.0 (2026-10-22)


### Features

* **media-generation:** Add the flux-3 and flux-3-edit models


### Bug Fixes

* **media-generation:** Rewrite descriptions and examples for AI agents

## 1.4.0 (2026-09-29)


### Features

* **media-generation:** Add notices array to response envelopes
* **media-generation:** Raise the prompt maxLength to 16384 characters


### Bug Fixes

* **media-generation:** Report none instead of unmapped for id-only model family and tier

## 1.3.0 (2026-09-24)


### Features

* **media-generation:** Add 26 models
* **media-generation:** Add the auto model-selection form

## 1.2.1 (2026-09-03)


### Bug Fixes

* **media-generation:** Drop the early-version note from the API description

## 1.2.0 (2026-07-22)


### Features

* **media-generation:** Add `generate_image_from_images`

## 1.1.0 (2026-07-15)


### Features

* **media-generation-api:** Add support for OAuth2 security scheme


### Bug Fixes

* **media-generation-api:** Use global security in endpoints

## 1.0.2 (2026-07-13)


### Bug Fixes

* **media-generation-api:** Document managed_asset as the default target

## 1.0.1 (2026-06-30)


### Bug Fixes

* **media-generation-api:** Mark used_by_request, remaining and limit as required in AddonQuota

## 1.0.0 (2026-06-28)


### Features

* **media-generation-api:** Add OpenAPI schema and release config
* **media-generation-api:** Release cleanup


### Miscellaneous Chores

* **media-generation-api:** Release 1.0.0

## 1.0.0 (2026-05-07)


### Features

* Initial public OpenAPI schema for Image Generation API (media generation)
