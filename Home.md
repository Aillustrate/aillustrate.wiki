This tool allows to generate images for various topics and concepts.  
By **topic** we mean the general domain to which images are related *(e.g. Innovations and technologies, Home Interior and Lifestyle, Nature and ecology)*  
By **concept** we mean what the images depict. We considered 3 types of concepts: *interiors, exteriors and items*, but this list can be broadened.

## Prerequisites

1. Clone the repo.
  ```bash
   git clone https://github.com/Aillustrate/wonderslide-interior-generation
   ```

2. Install requirements. 
  ```bash
  pip install -r requirements.txt
  ```
3. Load the model for image generation.  
In this project we used [architectureExterior_v110](https://civitai.com/models/135770/architectureexteriorsdlifechiasedammev110) based on StableDiffusion 1.5.   
You can use another model from [civitai](https://civitai.com/) using `load_model.sh` script. Just provide its id and name.    
You can also use models from [huggingface](https://huggingface.co/) (in that case you don't need to download them).

  ```bash
  load_model.sh 149716 architectureExterior_v110
  ```

## Quickstart

   Run via command line:
   ```bash
   python main.py --topic=[TOPIC] --concept_type=[CONCEPT_TYPE]
   ```

Or in Python:
   ```python
   # set your topic and concept type
   topic = [your topic] #e.g. Innovations and technologies
   concept_type = [concept_type] #e.g. interior

   # initialize the pipeline
   from main import ParllelPipeline
   pipeline = ParllelPipeline(topic, concept_type)

   # start the generation process
   pipeline.run(topic, concept_type)
   ```

Aso see the [notebook](https://github.com/Aillustrate/wonderslide-interior-generation/blob/main/example.ipynb) with examples.