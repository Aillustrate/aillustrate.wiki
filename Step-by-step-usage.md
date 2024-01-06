If you need to make the generation process more controlable or want to conduct some experiments, you may use the pipeline components separately.

# Preparations
1. Set your topic and concept type:
   ```python
   from utils import update_config
   topic = [your topic] #e.g. Innovations and technologies
   concept_type = [concept_type] #e.g. interior
   update_config(topic, concept_type)
   ```

2. Load the models:
   ```python
   from text_generators import get_llm
   from image_generator import get_pipe
   model, tokenizer = get_llm()
   pipe = get_pipe()
   ```

# Concepts   
3. Generate a list of concepts for your topic and concept_type:
   ```python
   from text_generators import ConceptGenerator
   concept_generator = ConceptGenerator(model, tokenizer)
   concept_generator.generate(save=True, rewrite=True);
   ```
   The list of concepts will be stored in `concepts\<concept_type>/<topic>.json`. You can edit it if you want.

# Prompts
4. Generate prompts for each of your concepts:
    ```python
    from text_generators import PromptGenerator
    prompt_generator = PromptGenerator(model, tokenizer)
    prompts = prompt_generator.generate(save=True, rewrite=True);
    ```
   The list of prompts will be stored in `generated_prompts/<topic>/<oncept type> (topic).json`. You can also edit them.

# Images  
5. Generate images for your prompts:
   ```python
   from image_generator import ImageGenerator
   image_generator = ImageGenerator(pipe)
   image_generator.generate(save=True);
   ```
   You will find the images in `images/<topic>`.