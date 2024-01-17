If you need to make the generation process more controlable or want to conduct some experiments, you may use the pipeline components separately.

# Preparations
1. Set your topic and concept type:
   ```python
   from image_generation_pipeline.utils import update_config
   topic = [your topic] #e.g. Innovations and technologies
   concept_type = [concept_type] #e.g. interior
   update_config(topic, concept_type)
   ```

2. Load the models:
   ```python
   from image_generation_pipeline.text_generators import get_llm
   from image_generation_pipeline.image_generator import get_pipe
   model, tokenizer = get_llm()
   pipe = get_pipe()
   ```

# Concepts   
3. Generate a list of concepts for your topic and concept_type:
   ```python
   from image_generation_pipeline.text_generators import ConceptGenerator
   concept_generator = ConceptGenerator(model, tokenizer)
   concept_generator.generate(save=True, rewrite=True);
   ```
The list of concepts will be stored in `concepts\<concept_type>/<topic>.json`. You can edit it if you want.

# Prompts
4. Generate prompts for each of your concepts:
    ```python
    from image_generation_pipeline.text_generators import PromptGenerator
    prompt_generator = PromptGenerator(model, tokenizer)
    prompts = prompt_generator.generate(save=True, rewrite=True);
    ```
The list of prompts will be stored in `generated_prompts/<topic>/<concept type> (topic).json`. You can also edit them.

5. (Optional) Check the generated prompts and regenerate if needed. 
   ```python
   from image_generation_pipeline.post_processor import PromptProcessor
   prompt_processor = PromptProcessor(prompt_generator=prompt_generator)
   prompts_to_regenerate, prompts = prompt_processor.process(save=True, auto_regenerate=True)
   print(prompts_to_regenerate) # {'too short': [], 'has intro': []}
   ```
  `PromptProcessor` finds and regenerates prompts that are **too short** (less than 5 words by default, but the miniumum length can be adjusted) or start with **intro phrases from the LLM** like `Here is your prompt`. The regenerated prompts will replace the old ones in the `generated_prompts/<topic>/<concept type> (topic).json`. If no such prompts were found or all of them were successfully regenerated, `prompts_to_regenerate` will be empty.

# Images  
6. Generate images for your prompts:
   ```python
   from image_generation_pipeline.image_generator import ImageGenerator
   image_generator = ImageGenerator(pipe)
   image_generator.generate(save=True);
   ```
You will find the images in `images/<topic>`.