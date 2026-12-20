# 问题一：为什么在common_init_from_params函数里面就会调用加载模型文件函数？
  因为模型涉及的上下文，单词推理tokens数量都是在参数里面传递的？所以需要根据参数解析结果，加载模型文件，配置不同参数。

# 问题二：debug参数配置如下，-n的含义是什么？
"-m", "Qwen3.5-0.8B-Q4_K_M.gguf",
"-p", "Hello, my name is",
"-n", "128"
-n 控制单次生成的最大 token 数

# 问题三：llama_init_from_model函数做了什么功能？

# 问题四：为什么llama_model_load_from_file函数被调用三次？

1. 参数拟合探测：common_init_result 构造时先调用 llama_params_fit（common/common.cpp:1150），内部 llama_get_device_memory_data 会加载模型来估算内存（src/llama.cpp:81）。这次用 no_alloc=true、use_mmap=false，只读元数据/规划 buffer，不用于推理。
2. 当需要减少上下文内存的情况发生，llama_params_fit_impl（src/llama.cpp）中329行代码也会调用llama_get_device_memory_data函数，进而调用到llama_model_load_from_file函数
3. 正式加载主模型：拟合结束后，同一构造函数执行真正的加载（common/common.cpp:1158），这份模型才用于推理。

   通过"--fit", "off"参数可以关闭上面1和2的调用

# 问题五：为什么common_params_parser_init函数执行期间会调用ggml_cpu_init函数？
因为rpc参数遍历了系统支持的back devices，具体调用了ggml_backend_cpu_reg，关键代码如下
```c
    if (llama_supports_rpc()) {
        add_opt(common_arg(
            {"--rpc"}, "SERVERS",
            "comma separated list of RPC servers (host:port)",
            [](common_params & params, const std::string & value) {
                add_rpc_devices(value);
                GGML_UNUSED(params);
            }
        ).set_env("LLAMA_ARG_RPC"));
    }
```
片段二
```c
static ggml_backend_registry & get_reg() {
    static ggml_backend_registry reg;
    return reg;
}
```

# 问题六：怎么确认llama-cli没有显性指定threads数量时，llama.cpp里面会设置多少个threads？
两个情况：
1️⃣参数传入 -t 4
代码会走common_params_parse_ex函数，触发如下的函数
```c
    add_opt(common_arg(
        {"-t", "--threads"}, "N",
        string_format("number of CPU threads to use during generation (default: %d)", params.cpuparams.n_threads),
        [](common_params & params, int value) {
            params.cpuparams.n_threads = value;
            if (params.cpuparams.n_threads <= 0) {
                params.cpuparams.n_threads = std::thread::hardware_concurrency();
            }
        }
    ).set_env("LLAMA_ARG_THREADS"));
```
2️⃣没有主动设置参数，会走postprocess_cpu_params函数处理,里面会调用函数cpu_get_num_math
```c
int32_t cpu_get_num_math() {
#if defined(__x86_64__) && defined(__linux__) && !defined(__ANDROID__)
    int n_cpu = sysconf(_SC_NPROCESSORS_ONLN);
    if (n_cpu < 1) {
        return cpu_get_num_physical_cores();
    }
    if (is_hybrid_cpu()) {
        cpu_set_t affinity;
        if (!pthread_getaffinity_np(pthread_self(), sizeof(affinity), &affinity)) {
            int result = cpu_count_math_cpus(n_cpu);
            pthread_setaffinity_np(pthread_self(), sizeof(affinity), &affinity);
            if (result > 0) {
                return result;
            }
        }
    }
#endif
    return cpu_get_num_physical_cores();
}
```




