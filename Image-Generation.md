# Image Generation

Image generation is the creation of new ML-generated images by using a model trained on massive datasets of representative images.

# No Code Generators

## [OpenAI DALL•E](https://labs.openai.com/)

DALL•E is OpenAI's deep learning model for generating images given text descriptions, and was trained on a dataset of 400 million public images and caption pairs. Of the options on this list, DALL•E might generate the most straightforward results.

## [Midjourney](https://www.midjourney.com/app/)

Midjourney is an image generator built by a company headed by David Holz, who co-founded Leap Motion. It must be used through its Discord bot at the moment. Of the options on this list, Midjourney generates the most stylized, "artistic" outputs.

![An image with 4 options drawn with Midjourney with the following prompt: a frame from a near - future anime drawn in the style of Akira and Ghost in the Shell. A technician stands in front of a mess of cables, near a behemoth of a computer, with many lights and physical interfaces and glowing screens. their work suit is emblazened with the Royal College of Art. highly detailed](https://user-images.githubusercontent.com/3166481/228509242-6f2bc8d3-ac9d-4b3e-8b3d-d35625cf6719.jpg)

Prompt:

```
a frame from a near - future anime drawn in the style of Akira and Ghost in the Shell.
A technician stands in front of a mess of cables, near a behemoth of a computer, with
many lights and physical interfaces and glowing screens. their work suit is emblazened
with the Royal College of Art. highly detailed

--v 5 --q 2 --s 250
```

## [Stable Diffusion](https://stablediffusionweb.com/#demo)

## [Jasper Art](https://www.jasper.ai/art)

# A note on bias

It's important to note that existing biases in the training dataset are reflected in the output in the model; i.e. if the training dataset has more men than women, or white individuals than individuals of color, as it often does, it will output more images of those people in situations where gender or race hasn't been specified.

OpenAI mentions some of these issues in their [DALL•E 2 system card](https://github.com/openai/dalle-2-preview/blob/main/system-card.md).

