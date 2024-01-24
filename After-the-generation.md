# Validating images
Unfortunately, not all generations are perfect. So you might need to look at them to filter out bad ones.  
In this [notebook](https://github.com/Aillustrate/wonderslide-interior-generation/blob/main/notebooks/image_validation.ipynb) you can find a simple interface which enables you to do so.

# Deleting similar images
Sometimes the generated images are quite similar (see the example).

<img src= 'https://github.com/Aillustrate/wonderslide-interior-generation/assets/78635473/e71eacbc-f612-4027-a7b0-6bd9bbc0f0b9' width='500px'>
<img src= 'https://github.com/Aillustrate/wonderslide-interior-generation/assets/78635473/d8b34a7b-f4e7-426b-a31a-ce760679e9e7' width='500px'>


You can use `image_finder.py` to find and delete them.

```bash
python3 image_finder.py ./images/Business\ and\ office/exterior/
```
This script will find all the similar images and output their names. If `--delete` is added, similar images will be automatically deleted.  
If you want to find similar images and choose which of them to delete by yourself, you can use the interface from this [notebook](https://github.com/Aillustrate/wonderslide-interior-generation/blob/main/notebooks/image_validation.ipynb).

# Archiving images

You can use `archive` function to zip your images.

```python
from aillustrate.utils import archive
archive('images/Innovations and technologies/interior')
```
The resulting archive will be saved in the `result` path.