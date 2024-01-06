# Pipeline types

There are two types of pipelines available. Both can be initialized and called in the save way.
1. **Parallel Pipeline** (default): generates a list of concepts, then generates a prompt for each concept and image for each prompts.
It is recommended if you are impatient to see the resulting images.

```python
from main import ParllelPipeline
pipeline = ParllelPipeline(topic, concept_type)
pipeline.run()
```

2. **Sequential Pipeline:** generates a list of concepts, then prompts for all concepts and only after that images for all prompts. 
It is recommended if you need to revise the inermediate results.

```python
from main import SequentialPipeline
pipeline = SequentialPipeline(topic, concept_type)
pipeline.run()
```

# Choose pipeline type in the command line interface
In the command line interface parallel pipeline is set as default. Pass ```--mode='sequential'``` if you want to use sequential pipeline.
Here is an example of a sequential pipeline to generate "Nature and ecology" exteriors:
```bash
python main.py --topic='Nature and ecology' --concept_type='exterior' --mode='sequential'
```