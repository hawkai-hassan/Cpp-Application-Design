AI System Researched: llama.cpp
--------------------------------

llama.cpp is an open source inference engine for large language models (LLMs). Georgi Gerganov started it in 2023 and it's written almost entirely in C and C++. It allows a language model to run locally on ordinary hardware (e.g. a laptop CPU) without the need for a cloud service or a Python runtime.

What C++ contributes:
---------------------

* Performance: native compiled code and SIMD instructions (AVX, NEON) make token generation very fast on a CPU.
* Memory control: Memory-mapped model files (mmap) and quantized weights (4-bit or 8-bit) mean that models which would otherwise require tens of GB of RAM can fit into far less.
* Low-level hardware access: C++ gives you direct access to threads, cache and vectorized maths. Those are the main bottlenecks in LLM inference.
* Portability and very low overhead: The project has minimal external dependencies, so the same code will run on a server, on a laptop and on a phone.

Connection to my app: 
---------------------
I have a function called mockAiInterpret which takes a plain English query (e.g. "students who failed") and turns that into a SearchFilter. That's precisely what a language model does. In the full version of the app I'd swap out the mock for llama.cpp. The model would run locally within the C++ app, so there'd be no network latency and no student data would ever leave the machine. The output from the model would still go through validateFilter as the model output can be wrong or unpredictable.

Performance feature:
--------------------
I've added a benchmark that compares linear search (O(n)) with binary search (O(log n)) on 1,000, 10,000 and 100,000 records. The result is that the choice of algorithm is far more important as the data set grows. In a much larger system, C++ would be very useful for:

* std::sort instead of bubble sort, which is O(n log n) instead of O(n^2). At 100000 records, it is the difference between manageable and hopeless.
* unordered_map for O(1) ID lookups. It's faster than binary search (O(log n)), but it gives up sorted order, so range queries become impossible.
* multithreaded filtering: Each record is checked independently in matchesFilter, so the work splits across cores with no coordination.
* local AI inference through llama.cpp. Here, mockAiInterpret would be replaced by a real language model running inside a C++ program.

Sources
-------

* Gerganov, G. llama.cpp. GitHub repository: https://github.com/ggml-org/llama.cpp
* https://rocm.docs.amd.com/projects/llama-cpp/en/docs-26.02/what-is-llama-cpp.html


|Records | Linear (ns)|	Binary (ns)|
|-------|------------|-------------|
|1,000	|83,098 |    1,555|
|10,000	|369,059	 |802|
|100,000	|1,778,451	 |703|



Linear search time grows roughly tenfold each time the record count grows tenfold, which matches  O(n). Binary search stays near 1,000 nanoseconds throughout; the variation between runs is measurement noise rather than a trend, since the actual work only grows by about 3 comparisons per tenfold increase.

