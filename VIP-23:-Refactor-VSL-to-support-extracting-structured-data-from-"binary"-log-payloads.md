# Synopsis

Instead of formatted log payloads, ``varnishd`` writes data into the log in a "raw" format using a relatively small set of data types. This is best illustrated with examples:

* ``Timestamp``: ``<ASCIIZ><8 byte double><8 byte double><8 byte double>``, where ``ASCIIZ`` stands for null-terminated ASCII
* ``(Be)RespStatus``: ``<2 byte uint>``
* ``(Be)ReqAcct``: ``<4 byte uint><4 byte uint><4 byte uint><4 byte uint><4 byte uint><4 byte uint>``
* ``*Header`` with ``*`` in ``Req``, ``Resp``, ``Bereq``, ``Beresp``: ``<ASCIIZ><ASCIIZ>``

The VSL API provides meta-data about the payload contents. This is just suggestive for the purposes of illustration, the actual implementation may end up looking very different:

* ``Timestamp``:
  * ``label``: ASCIIZ
  * ``t``: 8 byte double
  * ``since_start``: 8 byte double
  * ``since_last``: 8 byte double
* ``RespStatus``:
  * ``value``: 2 byte uint
* ``ReqAcct``, ``BereqAcct``:
  * ``hdr_rx_bytes``: 4 byte uint
  * ``body_rx_bytes``: 4 byte uint
  * ``total_rx_bytes``: 4 byte uint
  * ``hdr_tx_bytes``: 4 byte uint
  * ``body_tx_bytes``: 4 byte uint
  * ``total_tx_bytes``: 4 byte uint
* ``ReqHeader``, etc:
  * ``hdr``: ``ASCIIZ``
  * ``value``: ``ASCIIZ``

VSL clients can then make use of this information to extract formatted and possibly structured data from the log, for example in JSON format.

The "legacy" ASCII output for default ``varnishlog`` is not changed due to this refactoring.

# Why?

The proposal results from discussions following the change suggested in PR [#2869](https://github.com/varnishcache/varnish-cache/pull/2869). The ``varnishlog -j`` output suggested there simply moves current ASCII-formatted log payloads into JSON strings, always in a ``value`` field. For example:

```
        {
          "tag": "Timestamp",
          "value": "Fetch: 1542357390.535671 0.000107 0.000107"
        },
        {
          "tag": "RespStatus",
          "value": "200"
        },
        {
          "tag": "ReqAcct",
          "value": "803 0 803 427 4168 4595 803 4595"
        },
```
But that means that the JSON fields would have to be parsed, for example to get the byte totals from ``ReqAcct`` or the epoch time from ``Timestamp``. It also precludes the use of an integer data type for a tag like ``RespStatus``.

The proposed refactoring would:

* make it possible for a VSL client to obtain structured data directly from the log, for example for JSON (but doesn't preclude other structured formats)

* allow foreign language bindings (say a Varnish log reader for Go) to marshal data from the log directly into the other language's native data types

* probably make it possible for VSL clients to interpret log payloads across Varnish versions, when the contents and format change from time to time (if they can consistently read the meta-data across Varnish versions)

* reduce space requirements for the log (8 bytes for a double, for example, are smaller than the 17 bytes + space separator needed to format the epoch time in a Timestamp)

* maybe get ``varnishd`` to run a bit faster, since it will do less work to format log payloads

# How?

**XXX** ... Outline how this VIP can be implemented