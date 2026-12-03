# Moving from Python

The Rust version keeps the main advertising workflows and expands to 125 tools, compared with 78 in
[Python 1.2.0](https://github.com/EfrainTorres/armavita-meta-ads-mcp/tree/102f07fefa35dc94af5a00661ac51cfc16b63155).
Both versions use local stdio and AGPLv3-only licensing. Some inputs and results have changed,
including for tools whose names stayed the same.

## Update your setup

- Install the Rust executable and keep the server name `meta-ads-armavita` in your client config.
- Remove `meta_access_token` from tool calls. Use `META_ACCESS_TOKEN` or browser login.
- Remove `META_GRAPH_API_VERSION` from your config. The Rust build pins its API version.
- Use `--app-id` only with `--login`. On Windows, use an environment token.
- Put local uploads under `META_MEDIA_ROOT` and use paths relative to that folder.

See the [setup guide](SETUP.md) for configuration and permissions.

## Update your workflows

Results are structured objects rather than JSON strings. Read the `status` and `data` fields,
and handle the shared `error` object. Native image results remain image content.

Use the returned `next_cursor` as the next call's `page_cursor`; do not follow provider paging URLs.
Derived metrics and dataset quality use a Business ID; recommendations use an ad-account ID.
Existing-object writes may require the owning ad-account ID as well as the object ID.

| Python tool | Rust replacement |
| --- | --- |
| `search_pages`, `list_account_pages` | `list_pages` |
| `export_ad_image_file` | `read_ad_image`; save the returned image in your client |
| `clone_ad_creative` | Read the creative, then create a new one explicitly |
| `apply_recommendation` | Get its signature with `read_ad_inventory` (recommendations), then apply it with `manage_ad_extensions`; the old Python helper did not apply changes |
| `search_web_content`, `read_web_content` | Use the account, campaign, ad, and other domain tools directly |

The Rust version adds partnership revocation with `revoke_branded_content_ad_permission` and
four tools for reviewing changes: `build_mutation_plan`, `get_mutation_plan`, `apply_mutation_plan`,
and `discard_mutation_plan`. Their [approval requirements](../SECURITY.md#approving-changes) also
cover deletions. After an uncertain write result, check Meta before retrying.

The original 77 Rust tool names remain available. Reporting options and preview formats have grown;
new tools add lead forms, automation, catalog administration, comments, and asset management.
Use selected fields in `inspect_ad_object` when you need the full creative or targeting details.

## Upgrading to Meta API v27

The current Rust branch uses Graph and Marketing API v27. The published 2.0.0-rc.2 uses v26.

- **Lookalikes** now get their delivery locations from ad-set targeting. Remove `country` and
  `location_spec` from `lookalike_spec` when creating one. Existing audiences keep working.
- **Mobile devices** can expand by default for eligible new Sales ad sets targeting `user_device` or
  `user_os`. To keep your device limits, set `targeting.targeting_automation.individual_setting.device`
  to `false` in the typed tool or `0` in a mutation plan. Include the choice again when replacing
  an ad set's targeting.
- **Reach and frequency** quotes use `product_type` for Ads Burst and Ads Super Burst.
  Remove `meta_moment_maker_spec` from ad-set and prediction requests.
- **Product showcase** can turn on automatically when Meta finds a close catalog match. Set
  `opt_out_product_extensions` to `true` in `create_ad_creative`. In an advanced plan, set
  `degrees_of_freedom_spec.creative_features_spec.product_extensions.enroll_status` to `OPT_OUT`.
  To change the setting on an existing ad, create a replacement creative.
- **Instant Forms** support required, optional, or disabled phone verification through
  `fields.phone_otp_verification_type`. For `OTP_OPTIONAL`, include the eligible
  `fields.ad_account_id`. Keep using `is_phone_sms_verify_enabled` for legacy requests, or switch
  to the new field. Request `phone_otp_verification_type` in `read_lead_data` to see the saved mode.
- **Market reporting** uses `comscore_market`. Meta retired the `dma` breakdown on every API version.

[Meta's v27 changes](https://developers.facebook.com/documentation/ads-commerce/marketing-api/marketing-api-changelog/version27.0)
and [market reporting update](https://developers.facebook.com/documentation/ads-commerce/marketing-api/out-of-cycle-changes/occ-2026).

## Status

The Rust server is smoke tested and heavily used internally.
Please [report any issues](https://github.com/EfrainTorres/armavita-meta-ads-mcp/issues)
with the tool name and steps to reproduce.

For customer-audience uploads using mobile/app identifiers (`MADID`/`APPUID`), check Meta's hashing
requirements; its SDK and examples differ. Advanced features also depend on Meta permissions and
asset eligibility. WhatsApp-specific workflows are not included.
