# Determinism In Spring Engine

The synchronised code in Spring Engine is deterministic. Therefore certain considerations must be observed when working in these areas of code.

## Multi-threading

Multi-threading parts of the engine may offer the opportunity for better performance; however, there are several situations that can cause the engine to desync. So avoid the following:

* Do not trigger script call-backs during an mt section. Scripts, whether COB, BOS, Lua, or LUS, are not thread-safe. Collect the calls that need to be made and issue them in a proceeding single-threaded section.
* Synced parameters must not be modified in an mt section because they update the sync checksum on update. Store the new value in a separate parameter and apply the new value in a separate proceeding single-threaded section.
* When a parameter is updated when visited per job, the parameter needs to be expanded in an array with a number of entries equal to `ThreadPool::MAX_THREADS`. This allows each thread to tracking visiting the parameter without interfering with other threads' visits by using an index == thread number.
* Pay careful attention to whether a job output can influence an input into another job. For example, don't move units if the jobs also check the unit's position.

## SSE Instructions

Do not use the recipricol functions: Intel specified a maximum error guarantee, which allowed them to use make adjustments depending on the needs of each processor family, but that can result in different results at the bit level.

As a result, do not use the following SSE functions:

> _mm_rcp_ps()

> _mm_rcp_ss()

> _mm_rsqrt_ps()

> _mm_rsqrt_ss()
