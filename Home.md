# Demystifying the role of randomness in generative AI

## What is Generative AI?
Modern machine learning paradigm that can generate content from scratch. OpenAI, Copilot, Gemini are few of the generative tools available at our disposal.



### What problem generative models are trying to solve?

Imagine we are given a dataset of 2D images shown below. We only have access to these data samples (images). But we don't know what is the underlying target distribution (orange blob). 

If we can know this target distribution (in orange), we can then sample new data samples from this distribution. Unfortunately, it is not possible to know this target distribution (on the left) before hand.

![](images/slide-001.png)

Modern generative models work towards defining this distribution from a given data samples. On the right, one such distirbution is defined which is parameterized by parameters $\theta$. 
The hope is, when we sample from this model distribution (on the right), the generated sample would be as if generated from the target distribution (on the left).

![](images/slide-002.png)

The whole effort goes in optimizing the parameters $\theta$ so that the distance between the two distributions is minimal or zero.
Note that, we do not know the target distribution. How this distance is defined is a topic worth discussing later on.


## Impact of noise on genertive models

Noise represents the invisible hands working magically to ensure the generated results are as defined by the user (via text, voice or other means).


## Let's talk about noise!



