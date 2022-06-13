# Determinism In Spring Engine

The synchronised code in Spring Engine is deterministic. Therefore certain considerations must be observed when working in these areas of code.

## SSE Instructions

Do not use the recipricol functions: Intel specified a maximum error guarantee, which allowed them to use more efficient methods in later processors, but that can result in different results at the bit level.

As a result, do not use the following SSE functions:

> _mm_rcp_ps()

> _mm_rcp_ss()

> _mm_rsqrt_ps()

> _mm_rsqrt_ss()
