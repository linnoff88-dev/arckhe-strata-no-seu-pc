# Engine settings

<!-- Generated from data/settings-register.json by tools/settings_register.py --docs. Do not edit by hand; change the register. -->

The engine reads its settings from environment variables whose names start with `STRATA_`. The Terminal and the app choose what
your hardware needs, so most people never set one. This page lists the ones meant for people: switches that are off until you
turn them on, and switches that take a newer default back to the earlier behaviour. The other settings are for measuring and
debugging and are kept in `data/settings-register.json`.

A number or a word is set like any environment variable, for example `STRATA_KVA=1`. In the Terminal, `strata launch --set NAME=value`
puts it in the model's run configuration.

## Switches you can turn on (280)

Off unless you set them. The last column says where each one is described.

| Setting | Value | Applies to | Described in |
|---|---|---|---|
| `STRATA_ADAPT_FETCH` | number | NVIDIA and AMD | [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/) |
| `STRATA_ADAPT_FETCH_MIN` | number | NVIDIA and AMD | [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/) |
| `STRATA_ADAPT_OVERLAP` | text | NVIDIA and AMD | [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/), [OLDER_GPUS.md](OLDER_GPUS.md) |
| `STRATA_AMD_COMMUNITY_TUNING` | on / off | NVIDIA and AMD | [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/) |
| `STRATA_ARENA_FALLBACK_RESIDENT` | on / off | NVIDIA and AMD | [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/) |
| `STRATA_ARENA_MMAP` | on / off | NVIDIA and AMD, Intel Arc | [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/) |
| `STRATA_ARENA_PIN_GIB` | on / off | NVIDIA and AMD, Intel Arc | [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/), [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/), [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/) |
| `STRATA_ARENA_RAM_WAIT_S` | number | NVIDIA and AMD | [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/) |
| `STRATA_ARGMAX_MULTI` | number | NVIDIA and AMD, Intel Arc | [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/) |
| `STRATA_ARGMAX_ROWS_SM70` | number | NVIDIA and AMD | [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/) |
| `STRATA_ATTN_PRE75` | on / off | NVIDIA and AMD, Intel Arc | [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/), [OLDER_GPUS.md](OLDER_GPUS.md) |
| `STRATA_ATTN_RS` | number | Intel Arc | [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/) |
| `STRATA_AUX_CPUS` | on / off | NVIDIA and AMD | [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/) |
| `STRATA_AUX_STAGER` | number | NVIDIA and AMD | [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/) |
| `STRATA_BATCH_DECODE_SHARE` | number | NVIDIA and AMD, Intel Arc | [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/) |
| `STRATA_BATCH_MTP` | on / off | NVIDIA and AMD, Intel Arc | [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/) |
| `STRATA_BATCH_YIELD_CHUNKS` | number | NVIDIA and AMD | [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/) |
| `STRATA_CACHE_DIR` | on / off | Intel Arc | [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/) |
| `STRATA_CACHE_MESSAGE_BOUNDARY` | number | NVIDIA and AMD, Intel Arc | [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/), [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/) |
| `STRATA_CKPT_ASYNC` | on / off | NVIDIA | [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/) |
| `STRATA_CKPT_REREAD` | on / off | NVIDIA and AMD, Intel Arc | [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/), [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/) |
| `STRATA_CKPT_THREADS` | on / off | NVIDIA and AMD | [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/) |
| `STRATA_CKPT_VRAM_SLOTS` | number | NVIDIA and AMD | [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/) |
| `STRATA_COLD_OVERLAP` | number | NVIDIA and AMD | [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/), [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/) |
| `STRATA_COLD_TRACE` | on / off | NVIDIA and AMD | [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/) |
| `STRATA_COPY_ENGINE` | on / off | Intel Arc | [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/) |
| `STRATA_COPY_HIP_PRIO` | number | NVIDIA and AMD | - |
| `STRATA_DBG_GDN` | on / off | NVIDIA and AMD | [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/) |
| `STRATA_DENSE_F32` | number | NVIDIA | [COMMUNITY_BENCHMARKS.md](COMMUNITY_BENCHMARKS.md), [OLDER_GPUS.md](OLDER_GPUS.md) |
| `STRATA_DENSE_MMQ` | on / off | AMD, Intel Arc | [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/), [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/) |
| `STRATA_DEQUANT_SIDE` | on / off | NVIDIA and AMD | [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/) |
| `STRATA_DISJOINT_ADAPT` | number | NVIDIA and AMD, Intel Arc | [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/) |
| `STRATA_DMA_BATCH` | number | NVIDIA and AMD | [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/), [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/) |
| `STRATA_DOWN_WS` | on / off | NVIDIA and AMD | [OLDER_GPUS.md](OLDER_GPUS.md), [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/) |
| `STRATA_DS4_READ_PIECES` | number | NVIDIA and AMD | - |
| `STRATA_DS4_SLOT_GB` | number | NVIDIA and AMD | [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/) |
| `STRATA_DS4_SLOT_KEEP` | number | NVIDIA and AMD | [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/) |
| `STRATA_DUMP_FIRST_LOGITS` | on / off | NVIDIA and AMD, Intel Arc | [DGX_SPARK_LINUX.md](DGX_SPARK_LINUX.md) |
| `STRATA_DUMP_MOE_INPUT` | number | NVIDIA and AMD | [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/) |
| `STRATA_EMBED_VRAM` | on / off | NVIDIA and AMD | [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/) |
| `STRATA_EXCHANGE_ROTATE` | on / off | NVIDIA and AMD, Intel Arc, CPU | [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/), [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/) |
| `STRATA_EXPDEC_MINB` | number | NVIDIA and AMD | [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/) |
| `STRATA_EXPDEC_MINBLK` | number | NVIDIA and AMD | [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/) |
| `STRATA_EXPDEC_RB` | number | NVIDIA and AMD | [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/) |
| `STRATA_EXPERT_NIBBLE` | on / off | NVIDIA and AMD | [OLDER_GPUS.md](OLDER_GPUS.md), [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/) |
| `STRATA_EXPERT_NIBBLE_FMTS` | on / off | NVIDIA and AMD | [OLDER_GPUS.md](OLDER_GPUS.md) |
| `STRATA_EXPERT_NIBBLE_RECHECK` | on / off | NVIDIA and AMD | [OLDER_GPUS.md](OLDER_GPUS.md) |
| `STRATA_EXPERT_NIBBLE_SKIP` | on / off | NVIDIA and AMD | [OLDER_GPUS.md](OLDER_GPUS.md) |
| `STRATA_EXPERT_V2K` | on / off | NVIDIA and AMD, Intel Arc | [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/), [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/) |
| `STRATA_EXP_MODE` | on / off | NVIDIA and AMD, Intel Arc | [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/), [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/), [OLDER_GPUS.md](OLDER_GPUS.md) |
| `STRATA_F16_RANGE` | on / off | NVIDIA and AMD | [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/) |
| `STRATA_FETCH_THREADS` | number | NVIDIA and AMD, Intel Arc | [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/) |
| `STRATA_FILE_CACHE_OLD_RULE` | on / off | NVIDIA and AMD | [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/) |
| `STRATA_FILE_RELEASE` | on / off | NVIDIA and AMD, Intel Arc | [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/) |
| `STRATA_FILL_AHEAD` | number | NVIDIA and AMD, Intel Arc | [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/) |
| `STRATA_FS_SLOTS` | number | NVIDIA and AMD | [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/), [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/), [OLDER_GPUS.md](OLDER_GPUS.md) |
| `STRATA_GDN_CHUNK` | number | NVIDIA and AMD | [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/), [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/) |
| `STRATA_GDN_PIPELINE` | number | NVIDIA and AMD, Intel Arc | [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/) |
| `STRATA_GDN_REC_HEADS` | on / off | NVIDIA and AMD, Intel Arc | [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/) |
| `STRATA_GDN_TC` | number | NVIDIA and AMD | [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/), [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/) |
| `STRATA_GFX12_CHUNK` | text | AMD | [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/) |
| `STRATA_GFX12_RING` | on / off | AMD | [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/) |
| `STRATA_GFX906_ATTN_QUERY_SWIZZLE` | on / off | AMD | [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/) |
| `STRATA_GFX906_ATTN_REDUCE12` | on / off | AMD | [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/) |
| `STRATA_GRAPH_PRIO` | number | NVIDIA | [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/) |
| `STRATA_GR_DOWN_TG` | number | NVIDIA and AMD | [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/) |
| `STRATA_GR_SPLIT` | on / off | AMD | [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/) |
| `STRATA_HANDOFF_PIPE` | number | NVIDIA and AMD | [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/) |
| `STRATA_HC_PERSIST` | number | NVIDIA and AMD | [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/) |
| `STRATA_HC_Q8` | on / off | NVIDIA and AMD, Intel Arc, Mac | [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/), [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/), [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/) |
| `STRATA_HC_REQ8` | number | NVIDIA and AMD | [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/) |
| `STRATA_HEAD_HOST` | on / off | NVIDIA and AMD | - |
| `STRATA_HIPBLASLT_TABLE` | on / off | AMD | [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/), [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/) |
| `STRATA_HIPBLASLT_TUNING` | on / off | AMD, Intel Arc | [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/), [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/), [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/) |
| `STRATA_HIPBLASLT_VERBOSE` | text | AMD, Intel Arc | [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/) |
| `STRATA_HIP_ADAPT_KERNEL_COPY` | on / off | AMD, Intel Arc | [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/), [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/) |
| `STRATA_HIP_PROMPT_F16` | on / off | AMD, Intel Arc | [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/) |
| `STRATA_HIP_ROUTER_OLD` | on / off | NVIDIA and AMD, Intel Arc | [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/) |
| `STRATA_HIP_WMMA_MIN_Q` | number | AMD | [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/) |
| `STRATA_HOST_CORE` | on / off | NVIDIA and AMD, Intel Arc | [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/) |
| `STRATA_I8_DBG` | number | Intel Arc | [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/) |
| `STRATA_I8_GRF` | number | Intel Arc | [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/) |
| `STRATA_I8_MT` | number | Intel Arc | [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/) |
| `STRATA_I8_WG` | number | Intel Arc | [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/) |
| `STRATA_IO_PF_AHEAD` | number | NVIDIA and AMD | [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/) |
| `STRATA_IO_PF_GATE` | number | NVIDIA and AMD | [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/), [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/) |
| `STRATA_IO_PF_GATE_LO` | number | NVIDIA and AMD | [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/) |
| `STRATA_IO_PF_GATE_USEFUL` | number | NVIDIA and AMD | [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/) |
| `STRATA_IO_PF_STAGE` | number | NVIDIA and AMD | [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/) |
| `STRATA_IO_PF_THREADS` | number | NVIDIA and AMD | [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/) |
| `STRATA_IO_PREFETCH` | on / off | NVIDIA and AMD | [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/), [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/), [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/) |
| `STRATA_IO_PREFETCH_DEPTH` | number | NVIDIA and AMD | [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/) |
| `STRATA_IQ3S_MT1` | on / off | CPU | [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/) |
| `STRATA_IQ3S_WIDE` | number | Intel Arc | [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/) |
| `STRATA_IQ4_W4A8` | number | NVIDIA and AMD | [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/) |
| `STRATA_IQ512_FUSED_MAX` | number | CPU | - |
| `STRATA_IQ_STAGE_GRID` | on / off | NVIDIA and AMD, Intel Arc | [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/), [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/) |
| `STRATA_IQ_STAGE_TABLES` | on / off | NVIDIA and AMD | [OLDER_GPUS.md](OLDER_GPUS.md) |
| `STRATA_KVA` | on / off | NVIDIA and AMD | [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/), [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/) |
| `STRATA_KVA_ANY_MODEL` | on / off | NVIDIA and AMD | [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/) |
| `STRATA_KVA_CAPTURE` | on / off | NVIDIA and AMD | [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/) |
| `STRATA_KVA_CAPTURE_FP32` | on / off | NVIDIA and AMD | [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/) |
| `STRATA_KVA_GDN_NORM` | number | NVIDIA and AMD | [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/) |
| `STRATA_KVA_MIN_PROMPT` | number | NVIDIA and AMD | [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/) |
| `STRATA_KVA_MODE` | on / off | NVIDIA and AMD | [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/) |
| `STRATA_KVA_ONLY` | on / off | NVIDIA and AMD | [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/) |
| `STRATA_KVA_ORACLE` | on / off | NVIDIA and AMD | [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/) |
| `STRATA_KVA_SKIP` | on / off | NVIDIA and AMD | [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/) |
| `STRATA_KVA_SUFFIX` | number | NVIDIA and AMD | [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/) |
| `STRATA_KV_GROW` | on / off | NVIDIA and AMD, Intel Arc | [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/) |
| `STRATA_KV_GROW_HOLD` | number | NVIDIA and AMD | - |
| `STRATA_KV_HOST_DMA` | on / off | AMD, Intel Arc | [TROUBLESHOOTING.md](TROUBLESHOOTING.md) |
| `STRATA_KV_HOST_REGISTER` | on / off | NVIDIA and AMD | [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/) |
| `STRATA_KV_PREFETCH` | number | NVIDIA and AMD, Intel Arc | [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/) |
| `STRATA_KV_ROT` | on / off | NVIDIA and AMD, Intel Arc | [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/), [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/) |
| `STRATA_LEND_MIRROR` | number | Intel Arc | [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/) |
| `STRATA_LM_HIP` | on / off | AMD | - |
| `STRATA_LOGITS_DUMP` | on / off | NVIDIA and AMD | [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/) |
| `STRATA_LOGPOS_TOPK` | number | NVIDIA and AMD, Intel Arc | [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/), [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/) |
| `STRATA_LOOKUP_MAX_T` | on / off | NVIDIA and AMD | [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/) |
| `STRATA_MEMORY_LIMIT_MIB` | on / off | NVIDIA and AMD | [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/) |
| `STRATA_METAL_ARENA_GB` | number | Mac | [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/) |
| `STRATA_METAL_CONTIG` | number | Mac | [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/) |
| `STRATA_METAL_F16` | on / off | Mac | [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/) |
| `STRATA_METAL_GYRO_TILES` | on / off | Mac | [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/) |
| `STRATA_METAL_KEEP_FREE_GB` | number | Mac | [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/) |
| `STRATA_METAL_KEEP_HOST_WEIGHTS` | on / off | Mac | [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/) |
| `STRATA_METAL_KPROF` | number | Mac | [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/) |
| `STRATA_METAL_LEAVE_SHARE` | number | Mac | [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/) |
| `STRATA_METAL_MTP_CHAIN` | on / off | Mac | [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/) |
| `STRATA_METAL_PROMPT` | on / off | Mac | [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/) |
| `STRATA_METAL_PROMPT_CHUNK` | number | Mac | [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/) |
| `STRATA_METAL_PROMPT_EXPERTS` | on / off | Mac | [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/) |
| `STRATA_METAL_STREAM` | on / off | Mac | [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/) |
| `STRATA_METAL_TRACE` | on / off | Mac | [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/) |
| `STRATA_METAL_WIRE_ARENA` | number | Mac | [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/) |
| `STRATA_MIRROR_MIB` | number | Intel Arc | [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/), [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/) |
| `STRATA_MMQ_DIRECT` | number | NVIDIA and AMD | [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/), [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/), [OLDER_GPUS.md](OLDER_GPUS.md) |
| `STRATA_MMQ_GROUP_SORT` | text | NVIDIA and AMD | [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/) |
| `STRATA_MMQ_WS` | number | NVIDIA and AMD | [OLDER_GPUS.md](OLDER_GPUS.md), [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/) |
| `STRATA_MMVQ_IL_89` | text | NVIDIA and AMD | [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/), [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/), [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/) |
| `STRATA_MMVQ_IL_PF` | number | NVIDIA and AMD | [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/), [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/) |
| `STRATA_MMVQ_IL_ROWS` | on / off | NVIDIA and AMD | [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/) |
| `STRATA_MMVQ_WIDE_32` | number | Intel Arc | [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/) |
| `STRATA_MTP_KEEP` | on / off | NVIDIA and AMD | [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/) |
| `STRATA_MTP_Q8_SM60` | on / off | NVIDIA and AMD | [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/) |
| `STRATA_MTP_ROOM_MIN` | number | NVIDIA and AMD | [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/) |
| `STRATA_NIB_GU_PROTO` | number | NVIDIA and AMD | [OLDER_GPUS.md](OLDER_GPUS.md) |
| `STRATA_NO_ARENA_THP` | on / off | NVIDIA and AMD, Intel Arc | [TROUBLESHOOTING.md](TROUBLESHOOTING.md) |
| `STRATA_NO_AVXVNNI` | number | CPU | [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/) |
| `STRATA_NO_TQ_KERNELS` | number | CPU | [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/) |
| `STRATA_OWNED_PRICE` | on / off | NVIDIA and AMD, Intel Arc | [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/) |
| `STRATA_PARK_ASYNC` | on / off | NVIDIA and AMD | [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/) |
| `STRATA_PARK_TRACE` | on / off | NVIDIA and AMD | [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/) |
| `STRATA_PARK_VRAM_MIB` | number | NVIDIA and AMD | [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/) |
| `STRATA_PARTIAL_PIN` | number | NVIDIA and AMD, Intel Arc | [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/) |
| `STRATA_PARTIAL_PIN_GIB` | number | NVIDIA and AMD, Intel Arc | [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/) |
| `STRATA_PATTN_SM60` | number | NVIDIA and AMD | [OLDER_GPUS.md](OLDER_GPUS.md), [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/) |
| `STRATA_PA_V2T` | on / off | NVIDIA and AMD | [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/) |
| `STRATA_PCIE_AUTO_CANON` | on / off | NVIDIA and AMD | - |
| `STRATA_PCIE_FRAC_DEFAULT` | on / off | NVIDIA and AMD, Intel Arc | [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/), [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/) |
| `STRATA_PCIE_K_RULE` | text | NVIDIA and AMD | [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/) |
| `STRATA_PCIE_MIN1` | number | NVIDIA and AMD | - |
| `STRATA_PEER_NO_P2P` | number | NVIDIA and AMD | [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/) |
| `STRATA_PENALTY_PROMPT` | on / off | NVIDIA and AMD, Intel Arc | [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/) |
| `STRATA_PF_BATCH` | number | NVIDIA and AMD | [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/) |
| `STRATA_PF_DMA_PAGEABLE` | on / off | Intel Arc | [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/) |
| `STRATA_PF_FUSED_F16` | on / off | NVIDIA and AMD | [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/) |
| `STRATA_PF_FUSED_IQ2S` | text | NVIDIA and AMD | - |
| `STRATA_PF_FUSED_KQ` | on / off | NVIDIA and AMD, Intel Arc | [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/), [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/) |
| `STRATA_PF_FUSED_NATIVE` | on / off | NVIDIA and AMD, Intel Arc | [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/), [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/) |
| `STRATA_PF_FUSED_NT` | number | NVIDIA and AMD | [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/) |
| `STRATA_PF_FUSED_Q2N` | on / off | NVIDIA and AMD | [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/), [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/) |
| `STRATA_PF_FUSED_SM75` | on / off | NVIDIA and AMD | [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/) |
| `STRATA_PF_FUSED_WS` | on / off | NVIDIA and AMD | [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/) |
| `STRATA_PF_GROUP_SCRATCH` | number | NVIDIA and AMD | [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/) |
| `STRATA_PF_HC_REGION` | number | NVIDIA and AMD | [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/) |
| `STRATA_PF_I8` | on / off | Intel Arc | [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/) |
| `STRATA_PF_PEER_CPU` | number | NVIDIA and AMD | - |
| `STRATA_PF_SWITCH_MIN_T` | number | NVIDIA and AMD, Intel Arc | [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/), [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/) |
| `STRATA_PF_WMMA` | on / off | NVIDIA and AMD | [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/) |
| `STRATA_PF_WMMA2` | on / off | NVIDIA and AMD | [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/) |
| `STRATA_PIN_BY_NEED` | on / off | NVIDIA and AMD | [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/), [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/), [TERMINAL_LAUNCH.md](TERMINAL_LAUNCH.md) |
| `STRATA_PIN_GUARD` | number | NVIDIA and AMD | [TROUBLESHOOTING.md](TROUBLESHOOTING.md) |
| `STRATA_PIN_RESERVE_GIB` | number | NVIDIA and AMD | [TROUBLESHOOTING.md](TROUBLESHOOTING.md) |
| `STRATA_PIPED_CONCURRENT` | text | NVIDIA and AMD | [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/), [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/) |
| `STRATA_PIPED_CONCURRENT_PRIO` | number | NVIDIA and AMD | [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/) |
| `STRATA_PIPED_DECODE_MAX_MS` | number | NVIDIA and AMD | [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/) |
| `STRATA_PIPED_DECODE_MIN_MS` | number | NVIDIA and AMD | [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/) |
| `STRATA_PIPED_MTP` | on / off | NVIDIA and AMD | [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/), [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/) |
| `STRATA_PIPED_READ_PIECE` | number | NVIDIA and AMD | [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/) |
| `STRATA_PIPELINE_AUTO` | text | NVIDIA and AMD, Intel Arc | [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/) |
| `STRATA_PIPELINE_DEBUG` | on / off | NVIDIA and AMD, Intel Arc | [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/) |
| `STRATA_PIPE_ADAPT_EVERY` | on / off | NVIDIA and AMD | [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/), [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/) |
| `STRATA_PIPE_BYIELD_NODRAIN` | on / off | NVIDIA and AMD | [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/) |
| `STRATA_PLE_COMPACT` | on / off | NVIDIA and AMD | [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/) |
| `STRATA_PLE_COPY_STREAM` | on / off | NVIDIA and AMD | [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/) |
| `STRATA_POOL_CORES` | on / off | NVIDIA and AMD, Intel Arc | [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/), [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/) |
| `STRATA_PREFILL_AUTO_MAX` | number | NVIDIA and AMD, Intel Arc | [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/) |
| `STRATA_PREFILL_BORROW` | text | NVIDIA, AMD | [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/), [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/) |
| `STRATA_PREFILL_CPU_SHARE_BATCH` | on / off | NVIDIA and AMD | - |
| `STRATA_PREFILL_CPU_SHARE_MAX` | number | NVIDIA and AMD | [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/) |
| `STRATA_PREFILL_EQUAL` | on / off | NVIDIA and AMD, Intel Arc | [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/) |
| `STRATA_PREFILL_FIRST` | number | Intel Arc | [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/) |
| `STRATA_PREFILL_HELP` | number | NVIDIA and AMD, Intel Arc | [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/), [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/), [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/) |
| `STRATA_PREFILL_HELP_FRAC` | number | NVIDIA and AMD, Intel Arc | [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/) |
| `STRATA_PREFILL_HOST_PLAN` | on / off | NVIDIA and AMD | [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/), [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/) |
| `STRATA_PREFILL_ISSUER` | number | NVIDIA and AMD, Intel Arc | [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/) |
| `STRATA_PREFILL_LAYER_MAJOR` | on / off | NVIDIA and AMD | [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/) |
| `STRATA_PREFILL_MMQ` | number | NVIDIA and AMD, Intel Arc | [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/), [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/), [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/) |
| `STRATA_PREFILL_PIPE` | number | NVIDIA and AMD | [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/) |
| `STRATA_PREFILL_ROUTED_STREAM` | text | NVIDIA and AMD | [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/) |
| `STRATA_PREFILL_ROUTED_STREAM_DEPTH` | on / off | NVIDIA and AMD | [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/) |
| `STRATA_PREFILL_STREAM_ALL` | on / off | Intel Arc | [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/) |
| `STRATA_PREFILL_STREAM_MIN` | number | NVIDIA and AMD, Intel Arc | [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/), [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/) |
| `STRATA_PRIMARY_DEVICE` | number | NVIDIA and AMD | [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/) |
| `STRATA_PROMPT_ATTN_IMMA` | on / off | NVIDIA and AMD | [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/) |
| `STRATA_PROMPT_DIRECT` | on / off | NVIDIA and AMD | [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/) |
| `STRATA_PW_WITH_BATCH` | on / off | NVIDIA and AMD | [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/) |
| `STRATA_Q2_BITPLANE` | on / off | CPU | [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/) |
| `STRATA_Q36_FIXED_SLOTS` | on / off | NVIDIA and AMD | [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/) |
| `STRATA_Q36_READ_WINDOWS` | number | NVIDIA and AMD | [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/) |
| `STRATA_Q36_VERIFY` | on / off | NVIDIA and AMD | [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/) |
| `STRATA_Q6_PLANAR` | on / off | Intel Arc | [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/) |
| `STRATA_Q8_GATHER_WIDE` | on / off | NVIDIA | [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/) |
| `STRATA_Q8_SM60` | on / off | NVIDIA and AMD | [OLDER_GPUS.md](OLDER_GPUS.md) |
| `STRATA_QSA_CLUSTER` | number | NVIDIA and AMD, Intel Arc | [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/) |
| `STRATA_QSA_SPLIT_ATTN` | number | NVIDIA and AMD | [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/) |
| `STRATA_RAM_ADAPT` | number | NVIDIA and AMD | [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/), [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/) |
| `STRATA_RAM_KEEP_GIB` | number | NVIDIA and AMD | [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/) |
| `STRATA_RDNA2_SGEMM` | number | AMD | [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/) |
| `STRATA_RESIDENT_HEADROOM_GIB` | number | NVIDIA and AMD, Intel Arc | [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/), [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/), [TROUBLESHOOTING.md](TROUBLESHOOTING.md) |
| `STRATA_ROCBLAS_TUNING` | on / off | AMD | [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/) |
| `STRATA_ROCBLAS_VERBOSE` | text | AMD | [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/) |
| `STRATA_ROUTE_PER_TOKEN` | on / off | NVIDIA and AMD, Intel Arc | [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/) |
| `STRATA_ROUTE_PRIOR` | text | NVIDIA and AMD | [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/), [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/), [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/) |
| `STRATA_ROUTE_RESIDENT` | on / off | NVIDIA and AMD | [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/) |
| `STRATA_ROUTE_RESIDENT_MTP` | number | NVIDIA and AMD | [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/) |
| `STRATA_SCORES_HALVE` | number | NVIDIA and AMD | [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/) |
| `STRATA_SCORES_THREAD_TRACE` | text | AMD | [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/) |
| `STRATA_SELECT_LONG` | on / off | NVIDIA and AMD | [OLDER_GPUS.md](OLDER_GPUS.md), [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/) |
| `STRATA_SELECT_LONG_AT` | number | NVIDIA and AMD | [OLDER_GPUS.md](OLDER_GPUS.md) |
| `STRATA_SELECT_SIMT` | on / off | NVIDIA and AMD | [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/), [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/), [OLDER_GPUS.md](OLDER_GPUS.md) |
| `STRATA_SELECT_TWO_PASS_CHECK` | on / off | NVIDIA and AMD | [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/) |
| `STRATA_SELECT_TWO_PASS_MIN` | number | NVIDIA and AMD | [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/) |
| `STRATA_SM120_PERF` | number | NVIDIA | [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/) |
| `STRATA_SM121_PERF` | number | NVIDIA and AMD | [DGX_SPARK_LINUX.md](DGX_SPARK_LINUX.md) |
| `STRATA_SM70_TABLE` | number | NVIDIA and AMD | [COMMUNITY_BENCHMARKS.md](COMMUNITY_BENCHMARKS.md), [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/) |
| `STRATA_SM75_PERF` | number | NVIDIA | [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/) |
| `STRATA_SPEC_COUPLED` | on / off | NVIDIA and AMD | [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/) |
| `STRATA_SPEC_GUMBEL` | on / off | NVIDIA and AMD | [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/) |
| `STRATA_SPEC_MIN_TEMP` | number | NVIDIA and AMD | [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/) |
| `STRATA_SPEC_PROB` | on / off | NVIDIA and AMD | [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/), [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/) |
| `STRATA_SPEC_PROB_GATE` | on / off | NVIDIA and AMD | [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/) |
| `STRATA_SPEC_WATCH` | number | NVIDIA and AMD | [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/) |
| `STRATA_SPLIT_HEADROOM` | number | Intel Arc | [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/) |
| `STRATA_SPLIT_HEADROOM_TOL` | number | Intel Arc | [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/) |
| `STRATA_SPLIT_MTP_BATCH` | text | NVIDIA and AMD | [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/), [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/) |
| `STRATA_SPLIT_OVERLAP` | number | NVIDIA and AMD | [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/) |
| `STRATA_SPLIT_UNIFORM` | on / off | NVIDIA and AMD | [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/) |
| `STRATA_SPLIT_WAIT_MS` | number | NVIDIA and AMD | [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/) |
| `STRATA_SSD_GBPS` | number | NVIDIA and AMD | [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/) |
| `STRATA_STAGER_SLEEP` | on / off | NVIDIA and AMD | [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/) |
| `STRATA_STAGER_SSD` | on / off | NVIDIA and AMD | [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/) |
| `STRATA_STAGE_PIN` | number | NVIDIA and AMD | [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/) |
| `STRATA_STATE_HASH` | on / off | NVIDIA and AMD, Intel Arc | [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/) |
| `STRATA_SYCL_GEMM_STAGE` | on / off | Intel Arc | [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/) |
| `STRATA_TEST_BELL_SLEEP_US` | number | NVIDIA and AMD | [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/) |
| `STRATA_TOPK_MULTI` | on / off | NVIDIA and AMD | [OLDER_GPUS.md](OLDER_GPUS.md) |
| `STRATA_TOPK_OLD` | on / off | NVIDIA and AMD, Intel Arc | [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/) |
| `STRATA_TQ_ISA` | on / off | CPU | [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/) |
| `STRATA_UMA_HEADROOM_GIB` | number | NVIDIA and AMD, Intel Arc | [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/) |
| `STRATA_UNBUFFERED_LOAD` | on / off | NVIDIA and AMD, Intel Arc | [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/), [TROUBLESHOOTING.md](TROUBLESHOOTING.md) |
| `STRATA_VERIFY_ALL_SLOTS` | on / off | Intel Arc | [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/) |
| `STRATA_VERIFY_EARLY_PLE_FLAG` | number | NVIDIA and AMD | [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/) |
| `STRATA_VERIFY_NO_HOST` | on / off | Intel Arc | [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/), [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/), [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/) |
| `STRATA_VRAM_FREE` | on / off | NVIDIA and AMD | [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/), [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/) |
| `STRATA_WATCHDOG_S` | number | NVIDIA and AMD, Intel Arc | [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/) |
| `STRATA_WDDM_BUDGET` | number | AMD, Intel Arc | [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/) |
| `STRATA_WS_FAST` | number | NVIDIA and AMD | [OLDER_GPUS.md](OLDER_GPUS.md) |

## Switches that go back to earlier behaviour (58)

These behaviours are on by default. Setting the switch returns the earlier behaviour; the notes in the register say which
version made it the default.

| Setting | Value | Applies to | Named in the engine since | Described in |
|---|---|---|---|---|
| `STRATA_ADAPT_SIGNAL` | on / off | NVIDIA and AMD | v0.1.43.1 | [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/) |
| `STRATA_ATTN_V3` | on / off | NVIDIA and AMD | v0.1.45 | [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/) |
| `STRATA_BATCH_GROUPS_AUTO` | number | Intel Arc | v0.2.9 | - |
| `STRATA_BATCH_GROUPS_NV_SERIAL` | text | NVIDIA and AMD | v0.2.1 | [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/), [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/), [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/) |
| `STRATA_BATCH_MTP_SERIAL` | on / off | NVIDIA and AMD | v0.1.43.1 | [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/) |
| `STRATA_DEFAULTS` | text | NVIDIA and AMD | v0.2.7 | [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/), [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/), [DGX_SPARK_LINUX.md](DGX_SPARK_LINUX.md) |
| `STRATA_DEQUANT_WIDE` | number | NVIDIA and AMD | v0.1.44 | [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/), [OLDER_GPUS.md](OLDER_GPUS.md), [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/) |
| `STRATA_FILE_TIER_IDLE` | number | NVIDIA and AMD | v0.2.12 | [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/) |
| `STRATA_GDN_CHUNKED` | number | NVIDIA and AMD | v0.1.41 | [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/), [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/), [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/) |
| `STRATA_GFX1151_CHUNK` | text | AMD | v0.2.3 | [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/), [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/), [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/) |
| `STRATA_GFX1151_DEFAULTS` | on / off | NVIDIA and AMD | v0.1.40.1 | [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/), [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/) |
| `STRATA_GFX12_DEFAULTS` | on / off | NVIDIA and AMD | v0.1.42 | [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/) |
| `STRATA_GR_V3` | number | NVIDIA and AMD, Intel Arc | v0.1.40.1 | [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/) |
| `STRATA_HC_Q8_ALL_STAGES` | on / off | NVIDIA and AMD | v0.2.12 | - |
| `STRATA_HIP_QUEUE_PRIME` | on / off | NVIDIA and AMD | v0.2.1 | [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/), [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/), [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/) |
| `STRATA_IGPU_DEFAULTS` | on / off | NVIDIA and AMD | v0.2.1 | [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/) |
| `STRATA_IGPU_PROMPT_SET` | on / off | NVIDIA and AMD | v0.2.1 | [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/), [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/), [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/) |
| `STRATA_IL_PAD` | number | NVIDIA and AMD | v0.2.10 | - |
| `STRATA_IQ_MT_MIN` | on / off | NVIDIA and AMD, CPU | v0.1.40.1 | [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/), [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/), [OLDER_GPUS.md](OLDER_GPUS.md) |
| `STRATA_KEEP_MAPPING` | on / off | NVIDIA and AMD | v0.1.41 | - |
| `STRATA_METAL_LDB` | on / off | Mac | v0.2.10 | - |
| `STRATA_METAL_MTP_OVERLAP` | on / off | Mac | v0.2.10 | - |
| `STRATA_METAL_MTP_Q8` | on / off | Mac | v0.1.44 | [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/) |
| `STRATA_MMVQ_A2` | number | Intel Arc | v0.1.40.1 | [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/) |
| `STRATA_MMVQ_IL` | on / off | NVIDIA and AMD | v0.1.40.2 | [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/), [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/), [OLDER_GPUS.md](OLDER_GPUS.md) |
| `STRATA_MMVQ_IL_SM80` | text | NVIDIA and AMD | v0.2.7 | [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/), [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/), [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/) |
| `STRATA_MTP_BATCH_RING` | on / off | NVIDIA and AMD, Intel Arc | v0.1.40.1 | - |
| `STRATA_NAN_GUARD` | number | NVIDIA and AMD | v0.1.43 | [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/) |
| `STRATA_NO_IQ512` | on / off | CPU | v0.1.40.1 | - |
| `STRATA_NUMA_POOL` | on / off | CPU | v0.2.2 | [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/), [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/) |
| `STRATA_NUMA_SPLIT` | text | CPU | v0.2.2 | [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/), [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/) |
| `STRATA_NV_CHUNK` | on / off | NVIDIA | v0.2.11 | [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/) |
| `STRATA_PF_W16_CACHE_MIB` | on / off | NVIDIA and AMD | v0.2.9 | - |
| `STRATA_PF_XMX` | text | Intel Arc | v0.1.42 | [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/), [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/) |
| `STRATA_PIPELINE_ADAPT_ASYNC` | number | NVIDIA and AMD | v0.1.40.2 | - |
| `STRATA_PLE_AUTO_MMAP` | number | NVIDIA and AMD, Intel Arc | v0.1.43.1 | [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/) |
| `STRATA_PROMPT_ATTN_ESIMD` | number | Intel Arc | v0.2.9 | - |
| `STRATA_PROMPT_ATTN_OLD` | on / off | NVIDIA and AMD, Intel Arc | v0.1.40.1 | [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/), [OLDER_GPUS.md](OLDER_GPUS.md) |
| `STRATA_Q2_WARP` | on / off | NVIDIA and AMD | v0.1.45 | [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/) |
| `STRATA_Q36_CHUNK` | number | NVIDIA and AMD | v0.1.45 | [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/) |
| `STRATA_QFUSE_HC_LOCAL` | text | NVIDIA and AMD | v0.1.43 | - |
| `STRATA_QSA_EARLY_EXIT` | number | NVIDIA and AMD, Intel Arc | v0.1.40.1 | - |
| `STRATA_QSA_FUSE_NR` | on / off | NVIDIA and AMD | v0.2.10 | - |
| `STRATA_REMOTE_SPIN` | on / off | NVIDIA, AMD, Intel Arc | v0.1.40.1 | - |
| `STRATA_RESIDENT_PIN` | on / off | NVIDIA and AMD, Intel Arc | v0.1.40.1 | [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/), [TROUBLESHOOTING.md](TROUBLESHOOTING.md), [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/) |
| `STRATA_RING_BYTES` | on / off | NVIDIA and AMD, Intel Arc | v0.1.40.1 | [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/) |
| `STRATA_S2_SWIGLU_Q8` | on / off | NVIDIA and AMD, Intel Arc | v0.1.40.1 | - |
| `STRATA_SCORES_THREAD` | number | NVIDIA and AMD | v0.1.45 | [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/), [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/) |
| `STRATA_SELECT_OLD` | on / off | NVIDIA and AMD, Intel Arc | v0.1.40.1 | - |
| `STRATA_SM60_TABLE` | number | NVIDIA and AMD | v0.1.43 | [OLDER_GPUS.md](OLDER_GPUS.md) |
| `STRATA_SPLIT_CHUNK16K` | number | NVIDIA and AMD | v0.1.44 | [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/) |
| `STRATA_SPLIT_OWN` | on / off | NVIDIA and AMD, Intel Arc | v0.1.40.1 | [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/) |
| `STRATA_TOPK_SAMPLE` | number | NVIDIA and AMD | v0.1.45 | [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/) |
| `STRATA_TOPK_SPLIT` | number | NVIDIA and AMD | v0.1.45 | [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/) |
| `STRATA_TOPK_STREAM` | on / off | NVIDIA and AMD, Intel Arc | v0.1.40.1 | [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/), [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/), [TROUBLESHOOTING.md](TROUBLESHOOTING.md) |
| `STRATA_TQ_STAGE` | on / off | NVIDIA and AMD | v0.2.2 | [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/), [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/) |
| `STRATA_UMA_RESERVE_GIB` | on / off | NVIDIA and AMD | v0.2.2 | [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/), [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/) |
| `STRATA_XN_F16` | on / off | NVIDIA and AMD | v0.1.45 | [https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/](https://linnoff88-dev.github.io/arckhe-strata-no-seu-pc/) |
