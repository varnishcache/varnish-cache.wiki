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
