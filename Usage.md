# Quick Start
The quick start steps is in the [README.md](https://github.com/songyz2019/fetch_houston2013), since maintancing two documents and manually syncing them is actually an quite difficult thing.

# Install
1. Install via pip: `pip install fetch_houston2013`
2. No conda package
3. Install via uv: `uv add rs-fusion-datasets`

## Dependencies
We depends on serveral packages like numpy, scipy, scikit-image, jaxtyping and rasterio, if you're installing via pip and worries that rs-fusion-datasets will break your environments, check `pyproject.toml` before installing.  
PyTorch is a "soft" or "optional" dependency, we didn't add it to `pyproject.toml` in case some people using non-deeplearning framworks. If you're using torch, make sure you're using a newer version and please notice that if torch is installed, import rs-fusion-datasets will autmatically import torch.

# API Docs
Run `python -m pydoc -b rs_fusion_datasets` to see the API doc
The code is clear and straightforward now, so read the code is easy. We'll add docs before it gets diffucult to read

# Format Standard
All image in this package is 'CHW' format.

# Limitations
## Download 
We download datasets from these urls. Make sure you can access these websites.
```yaml
Houston2013: 
 - https://machinelearning.ee.uh.edu/2egf4tg8hial13gt/2013_DFTC.zip
 - https://github.com/songyz2019/fetch_houston2013/raw/8539c932284a0d2ae60e7f968f430c42d4d1c09a/data/2013_IEEE_GRSS_DF_Contest_Samples_VA.txt 
 - https://pastebin.com/raw/FJyu5SQX
Muufl: 
 - https://github.com/GatorSense/MUUFLGulfport
Trento:
 - https://github.com/tyust-dayu/Trento/archive/b4afc449ce5d6936ddc04fe267d86f9f35536afd.zip
```
These urls may change in the future, check the source code for the latest urls.

## Non-odd patch_size
Non-odd `patch_size`s are not recommended. But here's how non-odd `patch_size` works:
1. The "center pixel" (aka. the pixel for classification) is actually at the right-bottom pixel of the center location: `center_pixel=img[patch_size//2, patch_size//2]`
2. The actually patch_size equals to the patch_size argument for compatbility. This is implementd by a small trick to work with `patch_radius`.

## Caching
Sometimes, caches may cause bugs, you may remove `~/scikit_learn_data/<your dataset>` to clean cache and try again.


# Debugging
Enable debug logging：
```python
import logging
logging.basicConfig(level=logging.DEBUG)
```

# Compatbility
## Python 3.8 and earlier version
Type annotions like `Optional[str]` is not supported, so we decided to drop the support of python 3.8.  
It's still possible to support Python 3.8 and earlier version if we remove type annotions.  
But rs-fusion-datasets is a new package and, well, most old project using Python 3.8 and earlier won't have interest using a new package.  