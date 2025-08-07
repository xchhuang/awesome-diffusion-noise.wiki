# Demystifying the role of randomness in generative AI

## What is Generative AI?
Modern machine learning paradigm that can generate content from scratch. OpenAI, Copilot, Gemini are few of the generative tools available at our disposal.



### What problem generative models are trying to solve?

Imagine we are given a dataset (of 2D images) as shown below.
We only have access to these data samples (images). We do not know the underlying target distribution (orange blob).

#### Why do we care about the target distribution?

If we know this target distribution (in orange), we can then sample from this distribution. Unfortunately, it is not possible to know this target distribution (before hand).

![](images/slide-001.png)

#### How generative models learn the target distribution?

Modern generative models work towards defining this distribution using learnable parameters. We feed a lot of data samples (images) and the model tries to learn the underlying target distribution.

Below, on the right, one such distribution is defined which is parameterized by parameters $\theta$. 


![](images/slide-002.png)

The whole effort goes in optimizing the parameters $\theta$ so that the distance between the two distributions is minimal or zero.
Note that, we do not know the target distribution. How this distance $D(\cdot,\cdot)$ is defined is a topic worth discussing later on.


## Impact of noise on generative models

Noise represents the invisible hands that works *in stealth mode* to ensure the generative model learns well from the data samples. However, *not all random noises are effective in synthesizing semantically-faithful results* (Guo et al. 2024).

### Motivational examples

InitNO by Guo et al. 2024, develop a cross-attention score and a self-attention conflict score to initialize noise (more on that later).

![InitNO: Boosting Text-to-Image Diffusion Models via Initial Noise Optimization. Guo et al. 2024](images/initno.png)



Golden noise by Zhou et al. 2025 goes beyond and train a noise prompt network (NPNet) conditioned on text prompts. More on that later, but in the meantime, please enjoy the impact of this golden noise.

![Golden Noise for Diffusion Models: A Learning Framework. Zhou et al. 2025](images/goldennoise.png)

Video generation is equally affected by the noise used. Below we visualize the impact of warped noise by Zhang et al. 2024 (How I warp your noise).

<video src="images/hiwyn.mov" width="720" height="240" controls></video>

These examples show how noise can improve generative models without any architectural changes or extra training/fine-tuning.

## Let's talk about noise!



