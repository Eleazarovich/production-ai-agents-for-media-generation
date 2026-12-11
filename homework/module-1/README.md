# Homework 1: GPU Media Worker

I generated ten watercolor illustrations of a curious little fox exploring different places. I chose this idea to see how the same character description would carry across different scenes.

![A little red fox in a snowy landscape](results/fox-05.png)

- [Notebook](homework-1.ipynb) with the generation code and an offline cost calculation.
- [Recorded timings, prompts, and seeds](results/homework-results.json) for all ten images.
- [All ten PNGs](results/), including the snowy fox shown above.

| Homework question | Answer |
| --- | --- |
| Model | Sana 1.6B (`Efficient-Large-Model/Sana_1600M_1024px_diffusers`, fp16) |
| Modality | Image (512 × 512 PNG) |
| How it ran | One Nebius Serverless AI Endpoint, serving ten sequential requests |
| GPU | One preemptible NVIDIA L40S on the AMD platform (`gpu-l40s-d`, 16 vCPUs, 96 GiB RAM) |
| Median generation time | 3.44 seconds per image, measured by the notebook and including network time |
| Projected cost at 1,000 images | **$0.000889 per image** |

## Cost estimate

The Endpoint logs showed provisioning beginning at 15:04:19.348 on 11 Dec 2026, model loading beginning at 15:06:37.249, and the server ready at 15:07:26.517. That gives 137.901 s for startup and 49.268 s for model loading, including the weight download.

The [published Nebius preemptible compute rates](https://docs.nebius.com/compute/resources/pricing) give $0.8836 per hour for this configuration: $0.65 for the GPU, $0.08 for the vCPUs, and $0.1536 for RAM.

```text
Fixed cost      = (137.901 + 49.268) × 0.8836 / 3600 = $0.04594
Marginal cost   = 3.4351397 × 0.8836 / 3600            = $0.00084314/image
Cost at N=1,000 = fixed cost / 1000 + marginal cost  = $0.00088908/image
```

This estimate treats the full startup and loading interval as compute time. It assumes one startup and steady sequential generation. It excludes storage and time spent idle between readiness and generation.

For the module guide's API comparison, [fal's Sana API](https://fal.ai/models/fal-ai/sana) lists $0.001 per megapixel. If 512 × 512 output is billed by fractional megapixel, it costs $0.000262 per image and the Endpoint has no breakeven because its marginal cost is higher. If fal bills a minimum of one megapixel per request, the estimated breakeven is 293 images. The Sana pricing page does not specify a minimum.

## Reproduce

Run `uv sync --extra notebooks` and `uv run jupyter lab` from the repository root, then open the [homework notebook](homework-1.ipynb). Its first code cell computes the estimate from the saved results. The last two cells run the generation against your own Sana Endpoint.
