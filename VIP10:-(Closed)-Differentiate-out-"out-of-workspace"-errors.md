# Closed

The new general VCL_FAIL mechanism solves this problem.

# Synopsis

The out-of-workspace error reporting mechanism is currently (mis-) used for various error conditions which makes it unnecessarily hard for users to determine the actual error condition. We should put in place good error reporting

# Depends on

nothing

# Why

Should be obvious from the Synopsis

# How

The error conditions to be differentiated are
* real workspace exhaustion
* `http_max_hdr` exceeded, e.g. in `./bin/varnishd/cache/cache_http.c`
  * `http_SetHeader`
  * `http_PrintfHeader`
* setting HTTP fields to the empty string which must not be empty (`./bin/varnishd/cache/cache_vrt_var.c`)
  * `method`
  * `url`
  * `proto`
  * `reason`

Design plan noted by @lkarsten in https://varnish-cache.org/trac/ticket/1856#comment:10

> The ws overflow handling is wrong, but generalised it is a "vcl author did something stupid" kind of situation. Add a vcl_500 sub where a one-off 500 error can be configured, instead of the static one we serve now. We discussed this on the Rotterdam VDD, and the controversy was that the canned response should be per-request configurable. One solution to this is to allow the 500 response to be a 302, where the admin can redirect to a more descriptive page. 