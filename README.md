# StrixHaloMimo26

This project compares two ways to run **MiMo V2.6 Flash RL** on AMD
Strix Halo hardware. Can one machine running a mixed-quantization GGUF
retain the quality of the original model split across two machines?

| Configuration | Hardware | Runtime | Model |
| --- | --- | --- | --- |
| A | One Strix Halo | llama.cpp with HIP | Baekpica mixed GGUF |
| B | Two Strix Halo nodes | vLLM with tensor parallelism (TP2) | Xiaomi FP8/MXFP4 |

## What the paired tests found

The [first evaluation](https://github.com/0xfunboy/StrixHaloMimo26/blob/b23b34f3e8095dc06b53b170d1daf48e117d0c93/docs/mimo26/quality-retention-001/REPORT.md)
gave both configurations **21 passes out of 24**. They failed different
cases. The [follow-up](https://github.com/0xfunboy/StrixHaloMimo26/blob/b23b34f3e8095dc06b53b170d1daf48e117d0c93/docs/mimo26/quality-holdout-002/REPORT.md)
targeted three kinds of errors with 18 new tasks, split equally between
Italian and English.

| Follow-up task | A · single node | B · two nodes |
| --- | ---: | ---: |
| JSON semantics | 1/6 | 3/6 |
| Evidence extraction | 6/6 | 6/6 |
| Constraint handling | 2/6 | 3/6 |
| **Total** | **9/18** | **12/18** |

Both configurations used a 4096-token context with thinking disabled.
The [protocol](https://github.com/0xfunboy/StrixHaloMimo26/blob/b23b34f3e8095dc06b53b170d1daf48e117d0c93/docs/mimo26/quality-holdout-002/PROTOCOL.md) tests
specific weaknesses found in the first evaluation. Quantization, runtime
and node count all changed together, so the results cannot isolate the
effect of any single choice.

## Model preparation

The [initial setup](docs/mimo26/MIMO26_BOOTSTRAP.md) started from the
[DeepSeek baseline](https://github.com/0xfunboy/StrixHaloClusterDS41/tree/exp/ds41-q2-001).
The September 22 snapshot verified all 90 official files, including 67
safetensors files. At that point the mixed GGUF was still pending.
The [later artifact record](https://github.com/0xfunboy/StrixHaloMimo26/blob/b23b34f3e8095dc06b53b170d1daf48e117d0c93/docs/mimo26/evidence/mixed-b3794b22/README.md)
documents the revision used for the experiments above.

- Check the [official manifest](docs/mimo26/MIMO26_MODEL_OFFICIAL_MANIFEST.md)
  and its [SHA-256 checksums](docs/mimo26/manifests/mimo26-official.sha256).
- Review the local paths, available storage and pinned revisions in the
  [download script](scripts/mimo26/download-sequential.sh) before using it.
  The weights live outside Git.
- Inspect the [snapshot verifier](scripts/mimo26/verify_hf_snapshot.py)
  and [performance baseline](https://github.com/0xfunboy/StrixHaloMimo26/blob/b23b34f3e8095dc06b53b170d1daf48e117d0c93/docs/mimo26/perf-baseline-001/REPORT.md)
  before comparing a new run to the recorded results.

## Scope and lineage

The [MiMo model profile](https://github.com/0xfunboy/StrixHaloMimo26/blob/b23b34f3e8095dc06b53b170d1daf48e117d0c93/model-profile.json) keeps these configurations
separate. The experiments did not qualify automatic switching or a production
frontend. The [HaloClu workspace](https://github.com/0xfunboy/StrixHaloClusterGLM)
supplied the shared Go gateway, browser chat, Pi coding tools, model catalog
and cluster dashboard. Its GLM deployment instructions and speed measurements
apply to that earlier model.

[Workspace setup](WORKSPACES.md) · [Protected workspaces](docs/PROTECTED_WORKSPACES.md) ·
[Conversations](docs/CONVERSATIONS.md) · [Options](docs/OPTIONS.md) ·
[Third-party notices](THIRD_PARTY_NOTICES.md)

[License](LICENSE.md) · [Licensing and attribution](LICENSING.md)
