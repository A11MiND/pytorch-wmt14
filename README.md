# PyTorch WMT14 DE-EN

A drop-in replacement for `torchtext`'s `Multi30k` dataset URLs. `torchtext.datasets.multi30k`'s official download links are frequently dead, which breaks a lot of PyTorch machine-translation tutorials that depend on it. This repo hosts the WMT14 DE-EN dataset (from [Hugging Face](https://huggingface.co/datasets/wmt/wmt14)) repackaged in Multi30k's expected format, so you can point `torchtext` at it instead.

| Split | Samples |
|---|---:|
| Train | 228,000 |
| Validation | 3,000 |
| Test | 3,003 |

## Usage

Before loading the dataset, override `torchtext`'s Multi30k URLs to point here:

```python
from torchtext.datasets import multi30k

multi30k.URL['train'] = 'https://raw.githubusercontent.com/A11MiND/pytorch-wmt14/main/training.tar.gz'
multi30k.URL['valid'] = 'https://raw.githubusercontent.com/A11MiND/pytorch-wmt14/main/validation.tar.gz'
multi30k.URL['test'] = 'https://raw.githubusercontent.com/A11MiND/pytorch-wmt14/main/test.tar.gz'
```

Then use `torchtext.datasets.Multi30k` as normal — it will pull WMT14 DE-EN data from these URLs instead of the official (often unreachable) Multi30k source.

## License

All rights belong to the original WMT14 dataset authors, under the original dataset license. This repo only repackages the data for a URL workaround.
