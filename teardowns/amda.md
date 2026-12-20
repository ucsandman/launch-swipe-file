# AMDA

## The launch
AMDA is a clean-room, pure-Rust GPU runtime that runs unmodified CUDA binaries on AMD GPUs on Linux, launched as a Show HN on December 15, 2026 pointing at its GitHub repo. The title carried the whole pitch: run CUDA binaries on AMD GPUs without ROCm, in 10 MB, in pure Rust. It is Apache 2.0, the repo was created November 20, 2026, and the first release followed on December 16.
Sources: https://tensorrigs.com/blog/amda-cuda-on-amd-without-rocm/, https://github.com/cleett/amda

## What they did
- Put the size contrast in the title. The usual ROCm install is described as 10 to 25 GB; AMDA's core runtime is 10.04 MiB, std-only Rust with zero external crates, talking directly to the Linux kernel's /dev/kfd interface instead of the HIP and ROCr stack.
  Sources: https://vramlab.dev/en/amda-cuda-amd-gpus-without-rocm, https://hnlite.net/item/50906026
- Wrote the Show HN post like a spec sheet. Architecture, graph fusion, tiered JIT, embedded kernels, then same-GPU numbers against stock ROCm running an unmodified llama.cpp CUDA binary, with full logs in the repo docs.
  Source: https://hnlite.net/item/50906026
- Published the caveats in the launch post itself. No cuDNN, cuFFT, or cuSPARSE, no raw SASS translation, and physical silicon numbers only from MI300X and MI325X datacenter cards, with consumer RDNA support verified in simulation and real hardware reports explicitly requested.
  Source: https://hnlite.net/item/50906026
- Turned readers into testers. The project asks GPU owners to run a hardware report script and post the result in a GitHub issue, which converts the exact audience with the missing hardware into the validation pipeline.
  Source: https://tensorrigs.com/blog/amda-cuda-on-amd-without-rocm/

## What worked
- The post landed: one tracker recorded a score of 200 with 59 comments, and launch coverage put it at 181 points and 52 comments on December 15.
  Sources: https://news.gcombinator.com/item?id=50906026&raw=1, https://tensorrigs.com/blog/amda-cuda-on-amd-without-rocm/
- The numbers were specific and checkable. On an MI300X, the developer reported 1,007.3 tokens per second decode on Qwen2.5-0.5B, 1.28 times stock ROCm, with 100% greedy token parity. Those are the developer's own benchmarks on datacenter hardware, stated as such.
  Source: https://hnlite.net/item/50906026
- Honesty about scope kept the thread constructive. Within a day, owners reported broken output on an RX 9070 XT and GPU resets on Strix Halo and RDNA 3 cards, and candidate patches for the crashes appeared within hours. The launch post had already said consumer hardware was unverified, so the reports read as collaboration, not exposure.
  Source: https://tensorrigs.com/blog/amda-cuda-on-amd-without-rocm/
- The enemy was a stack, not a company. Skipping a 10 to 25 GB install is a grievance every AMD user already has, so the launch needed no market education.
  Source: https://vramlab.dev/en/amda-cuda-amd-gpus-without-rocm

## Takeaways for LegCli
- Put the contrast in the title. AMDA's 10 MB against 25 GB is the whole story in one line. LegCli's equivalent is one plain-file bundle against a lost session: name both sides of the contrast in the Show HN title, not just the product.
- Publish the caveats in the launch post, before the comments find them. AMDA said consumer hardware was unverified and got testers instead of takedowns. LegCli should state which agents and surfaces are proven and which are not, in the post itself.
- Give readers a script, not a survey. The hardware report script turned missing coverage into contributions. A LegCli diagnostic that reports which agent, version, and session state a user has would do the same for compatibility.
- Specific numbers with logs beat adjectives. Tokens per second, parity, and a docs folder of hardware reports made a solo project credible. LegCli should show a real handoff bundle and the next agent continuing from it, with the artifact attached.
