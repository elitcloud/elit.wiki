# Tutorials

## Install

```bash
pip install elit
pip3 uninstall mxnet-cu92 -y # Shall we rely on mxnet-cu92 instead of mxnet?
pip3 uninstall mxnet -y
pip3 install mxnet-cu92 -y
```

The current version (`elit 0.1.32`) works only on GPU, since the embedding interface `gluonnlp.embedding.create` throws `mxnet.base.MXNetError: [11:33:12] src/storage/storage.cc:143: Compile with USE_CUDA=1 to enable GPU usage` on CPU.

## Demos

All demos are in [elit/tests/demo](https://github.com/elitcloud/elit/tree/develop/elit/tests/demo). We have 5 components  released in this version, which are `EnglishTokenizer`, `POSTagger`, `NERTagger`, `DependencyParser` and `SDPParser`. Except for the rule-based `EnglishTokenizer`, every component needs to be loaded in a similar way, see following example.

```python
pos_tagger = POSTagger()
pos_tagger.load()
```

The `load` method downloads pretrained models from our S3 bucket (elitcloud-public-data) automatically.