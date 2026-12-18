---
layout: project
title: "LGCount: Layout-Guided Diffusion for Zero-Shot Object Counting"
hero_title: "LGCount"
subtitle: "Layout-Guided Diffusion for Zero-Shot Object Counting"
year: 2026
venue: "Preprint"
authors: "D'Alessandro, Mahdavi-Amiri, Hamarneh"
task: "Fine-Grained Object Counting"
splash: "/images/lgcount_hero.jpg"
image: "/images/lgcount_demo.jpeg"
arxiv: 2611.33344
github: adrian-dalessandro/LGCount
demo: https://huggingface.co/spaces/adriano-dalessandro/lgcount
description: "A vision-language model writes a layout saying what to count, where, and what to ignore; a diffusion counter turns it into a density map."
---

## Counting is mostly an argument about what counts

Hand someone a photograph of a flock of flamingos standing in still water and
ask them to count the birds. Do the reflections count? Or a basket of mixed
eggs: do you want the quail eggs, the chicken eggs, or all of them?

Every counting method has to settle that question before it can start counting,
and the way a method lets you settle it is the most interesting thing about it.
Zero-shot counters let you type a class name, which scales but is thin: a name
cannot say *not the ones in the reflection*, cannot say *the pods, not the peas
inside them*, and struggles to separate two fine-grained categories that look
nearly identical. The recent fix is to mine **pseudo-exemplars** — use the text
to retrieve a few boxes, then feed those into a few-shot pipeline — which uses
language as a weak retrieval mechanism and discards everything structured about
it.

We see pseudo-exemplar mining as a small instance of a larger question: *what is
in this image, where is each relevant object, what are the distractors, and how
do they relate?* A method that answers the larger question gets the smaller one
for free.

---

## Prompting with a Layout: Coarse Localization and Semantic Reasoning

Vision-language models answer that larger question of what to count, and recent ones can write the answer down as a structured **layout**: a json data structure with named objects, descriptions and coordinates.

<figure class="wide">
  <img src="{{ '/images/lgcount_layout.png' | relative_url }}" alt="A layout written for a photograph of waterfowl: a declared region, three target rows for female mallards, and seven negative rows covering mute swans, a male mallard, and Canada geese." />
  <figcaption>A layout for <em>count the female mallards</em>. It names a region,
  points at a few instances, and writes down its own negatives without any user
  input beyond the class name.</figcaption>
</figure>

A layout is a richer specification than a box because it carries a more complete structure of the scene. It says which of two lookalikes is meant, which region holds them, which objects to ignore, and what counts as a single object. For example, a photograph of a pea pod is equally a photograph of the peas inside it, and only text can say which you meant. It adapts to each individual image, and it requires no additional annotation. 

---

## Two Responsibilities and Two Models

A layout says *what* to count. It does not say *how many* objects there are. VLMs do not produce calibrated counts or density maps, so we defer that job to a downstream counter. Thus, we satisfy the two responsibilities were two models. The VLM for producing the layout by analyzing the scene, and the counter for converting that layout into a density map.

<figure>
  <img src="{{ '/images/lgcount_method.png' | relative_url }}" alt="The LGCount pipeline: one photograph and two different requests go to a prompt upsampler, which writes two different layouts, which a counter turns into two different density maps." />
  <figcaption>One photograph, two requests. The upsampler writes a different layout for each; the counter turns each layout into a different density map whose sum is the count.</figcaption>
</figure>

The upsampler supplies the semantics and the counter supplies the magnitude, and the measurements follow that split. The upsampler alone is already a reasonable counter where scenes are sparse and the difficulty is semantic, reaching 8.80 MAE on LOOKALIKES, but it degrades badly as scenes become dense, with an RMSE of 67.97 on FSC-147. Adding the counter nearly halves MAE on FSC-147 and cuts its RMSE more than threefold, while the gain on LOOKALIKES is smaller.

The counter itself is a text-to-image diffusion model adapted into a dense predictor. The field has coalesced around detection backbones, which are not designed to consume a layout; recent generators are, because they separate comprehension from synthesis, where a VLM writes the layout and the generator is trained to follow it. Rather than teach a detector to follow instructions, we took a model that already follows instructions and taught it to count, reading the layout alongside the image latents and predicting a density map in a single forward pass with no iterative denoising.

---

## The Training Data: Synthetic Counterfactuals

FSC-147 provides a single category per image, so every prompt has the same answer and a model can satisfy its loss by ignoring the text. We therefore build **synthetic counterfactual scenes** that pair one image with several instructions, each with its own density map. A model that ignores the prompt cannot fit such data.

<figure>
  <img src="{{ '/images/lgcount_training.jpg' | relative_url }}" alt="Ten synthetic scenes, each containing two co-mingled populations with separate point annotations: crows and song sparrows, stones and aquamarines, salami and ribs, black beans and chickpeas, beanies and baseball caps." />
  <figcaption>Counterfactual training scenes. Two populations share one
  photograph, and each has its own answer.</figcaption>
</figure>

Training without them costs 2.51 MAE on FSC-147 and 4.71 on LOOKALIKES, the larger loss falling on the benchmark that requires telling similar categories apart. The cost in RMSE is larger still on both, which is the signature of a categorical failure rather than a uniform one: with nothing forcing the layout to be read, the counter falls back on the dominant repeating object, and where that is not the requested category it is wrong by a large margin rather than a small one.

---

## What it buys you

<figure>
  <img src="{{ '/images/lgcount_qualitative.jpg' | relative_url }}" alt="Twenty predictions: fine-grained pairs on identical photographs, granularity pairs, body parts, and a reflection pair." />
  <figcaption>In each pair the photograph is identical, and only the request —
  and the layout it produces — differs.</figcaption>
</figure>

The fine-grained pairs are the clearest evidence that the counter follows the specification, with lookalike categories separated under different prompt specifications. Granularity is controlled the same way. Asked for pea pods the counter places mass on the pods, and asked for peas on the same image it places mass on the loose peas around them. Feet, hands and heads are each requested in turn on one photograph of a group of people. The final pair asks for a region rather than a category: the people beside a pool, and then the people reflected in it.

---

## Try it

There is a [**live demo**](https://huggingface.co/spaces/adriano-dalessandro/lgcount)
running on free GPU: pick a photograph, pick a layout, and watch where the
density lands.

The [**code**](https://github.com/adrian-dalessandro/LGCount) runs both stages,
and the [**paper**](https://arxiv.org/abs/{{ page.arxiv }}) has the full tables
and ablations.

<figure>
  <img src="{{ '/images/lgcount_splash.jpg' | relative_url }}" alt="Flamingos counted with and without their reflections; a basket of eggs counted as quail eggs and then as chicken eggs." />
</figure>

---

## Citation

```bibtex
@article{d2026lgcount,
  title   = {LGCount: Layout-Guided Diffusion for Zero-Shot Object Counting},
  author  = {D'Alessandro, Adriano and Mahdavi-Amiri, Ali and Hamarneh, Ghassan},
  journal = {arXiv preprint arXiv:2611.33344},
  year    = {2026}
}
```
