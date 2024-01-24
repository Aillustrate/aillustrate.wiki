# Archiving images

You can use `archive` function to zip your images.

```python
from aillustrate.utils import archive
archive('images/Innovations and technologies/interior')
```
The resulting earchive will be saved in the `result` path.

# Validating images
In this [notebook](https://github.com/Aillustrate/wonderslide-interior-generation/blob/main/notebooks/image_validation.ipynb) you can find a simple interface which enables you to look at the generated images and delete bad ones.

# Deleting similar images
Sometimes the generated images are quite similar. You can use `image_finder.py` to find and delete them.

```bash
python3 image_finder.py ./images/Business\ and\ office/exterior/
```
This script will find all the similar images and output their names. If `--delete` is added, similar images will be automatically deleted.
If you want to find similar images and choose which of them to delete by yourself, you can use the interface from this [notebook](https://github.com/Aillustrate/wonderslide-interior-generation/blob/main/notebooks/image_validation.ipynb).