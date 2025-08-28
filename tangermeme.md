Loading ChromBPNet models trained in this repo with tangermeme - https://github.com/jmschrei/tangermeme


> [!Warning]
> We advise not to use [bpnet-lite](https://github.com/jmschrei/bpnet-lite) to train ChromBPNet models. Several users have reported that the performance of ChromBPNet models trained using bpnet-lite significantly underperforms those trained using this official ChromBPNet repo.

You can use [bpnet-lite](https://github.com/jmschrei/bpnet-lite) to load models trained from this repository. Once the models are loaded into PyTorch, you can then proceed to use Tangermeme functions with the loaded models.

Loading chrombpnet_nobias.h5 model with bpnet-lite repo - 

```
from bpnetlite import BPNet
accessibility_model=/path/to/chrombpnet_nobias.h5
acc = BPNet.from_chrombpnet(accessibility_model)
```

Loading chrombpnet.h5 model with bpnet-lite repo - 

```
from bpnetlite import ChromBPNet
bias_model=/path/to/bias_model_scaled.h5
accessibility_model=/path/to/chrombpnet_nobias.h5
chrombpnet = ChromBPNet.from_chrombpnet(bias_model, accessibility_model)
```

you can then proceed to use these models with tangermeme. 