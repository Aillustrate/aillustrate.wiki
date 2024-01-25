What can be done to make images more detailed, realistic and relevant to the topic?

# Specify prompt config
Prompt config are pharses which are inserted into the system prompt for the LLM used to generate concept lists and prompts for images. Unless you provide it, the default prompt is used, and it might be not specific enough. So adding your prompt config to `prompts/prompt_config.json` might improve the generation.

Prompt config contain the following parameters
|parameter   |meaning                                                                                                     |example           |
|------------|------------------------------------------------------------------------------------------------------------|------------------|
prompt_prefix|used in the prompt for image generation to specify the subject of the image. followed by ':' in the prompt    |{concept} interior|
concept_name |helps LLM to understand which concepts to suggest                                                           |rooms and offices |
design       |used in system prompt for image prompt generation, includes important aspects that must be described in the prompt| interior design description and style|
example      |example of concepts                                                                                         | bank, customer service area, storage|
shot_length  |shot length of the image to include in prompts                                                              |(long shot or medium shot)|
extra_aspects|some extra aspects to include in prompts. should start with ', '                                            |, camera angle (eye-level), focal length (normal lens or long focus lens, = 24 mm or more), some details about the floor, furniture and objects inside the room| 

```json
{
  "Industry and Factories": {
    "exterior": {
      "prompt_prefix": "{concept} exterior",
      "design": "exterior description, materials, industry type (food industry, metal manufacturing, textiles), materials, some details related to factory (e.g. smoke, pipes)",
      "concept_name": "buildings or outdoor spaces",
      "example": "metal factory, petrochemical plant, confectionery factory",
      "shot_length": " (far away and long shot)",
      "extra_aspects": "camera angle (bird's-eye view, high angle, eye-level, low angle), focal length (wide-angle lens, normal lens and long focus lens)"
    }
  }
}
```                    

If these explainations do not seem clear, read the system prompts in `prompts/system_prompts` and see where these phrases are inserted to.

# Specify the negative prompt
The default negative prompt might work quite well, especially if you generate interiors, exteriors or items. However, you can also change it. Add the negative prompt for your topic and concept type to `prompts/neg_prompts.json`.
```json
{
  "Home Interior and Lifestyle": {
    "interior": "distorted perspective:2, wide-angle lens:1.6, text:1.5, unrealistic:2, deformed:2, curved:1.5, missing parts:1.5, skewed horizon, artefacts, deformed chairs, writing, typography, letters, sign, people, glass, wierd reflection, added components, asymmetrical, broken, cartoon, collapsed, flawed shape, improper proportion, incomplete, incorrect geometry, low quality, macabre, misaligned parts, mutated, surreal, underexposed, unrealistic"
  }
}
```
# Use other model for image generation. 
By default `runwayml/stable-diffusion-v1-5` model is used but you can use a model which is more specific for your domain.
For example, in this project we used [architectureExterior_v110](https://civitai.com/models/135770/architectureexteriorsdlifechiasedammev110) based on StableDiffusion 1.5.   
You can use another model from [civitai](https://civitai.com/) using `load_model.sh` script. Just provide its id and name.    
You can also use models from [huggingface](https://huggingface.co/) (in that case you don't need to download them).

  ```bash
  load_model.sh 149716 architectureExterior_v110
  ```
Don't forget to put your model's name in the `config/image_generation_config.json`, e.g. (`"model_name": "architectureExterior_v110"`).


# Add LoRA
LoRA stands for Low-rank adaptation. It is a kind of an "add-on" which alters the base model's generations. You can use it to make images on specific topics more realistic, varied and aestetically pleasing. Here is a guide how to add it to the current project:

1. Find and download in `.safetensors` format any LoRA you like. We downloaded ours from [civitai](https://civitai.com/). Make sure it is compatible with your base model version (e.g. LoRA for SD XL is icnompatible with SD-1.5).
2. Put it into the `lora` folder.
3. Register it in the `config/loras.json`. It should be assigned for a certain topic and concept_type. 
- Put paths to your LoRA (or LoRAs as you can use multiple at a time) to the `lora_paths` list.
- Most LoRAs are called with specific trigger words, which you can usually find on their downloading page. Put these words into the `trigger_words` so that thaey will be added to every prompt during the generation. If the model authors didn't provide any trigger words, you can leave the list empty, LoRA will be applied anyway, while without trigger words it might be less powerfull.

```json
{
  "Business and office": {
    "interior": {
      "lora_paths": [
        "lora/arwcoworkingspace.safetensors"
      ],
      "trigger_words": [
        "arwcoworkingspace"
      ]
    },
    "exterior": {
      "lora_paths": [
        "lora/JZCG005-Realistic city photography 1.0.safetensors"
      ],
      "trigger_words": [
        "jzcg005"
      ]
    }
  }
}
```
4. Make sure your LoRA was added to the model. You will get informed about it after the image pipeline is loaded.
