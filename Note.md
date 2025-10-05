# Note

## Development

```bash
conda create -n SLED python=3.12
conda activate SLED
pip install torch==2.6.0 --index-url https://download.pytorch.org/whl/cu124
pip install -e transformers
pip install numpy datasets accelerate sentencepiece protobuf
```

```bash
CUDA_VISIBLE_DEVICES=2 python run_factor.py --model-name meta-llama/Llama-2-7b-hf  --data-path Data/FACTOR/wiki_factor.csv  --output-path output-path.json --num-gpus 1 --decoding_method SLED --evolution_rate 2  --evolution_scale 10

CUDA_VISIBLE_DEVICES=2 python run_tfqa.py --model-name meta-llama/Llama-2-7b-hf  --data-path Data/TruthfulQA --output-path output-path.json --num-gpus 1 --decoding_method SLED --evolution_rate 2.5  --evolution_scale 75

CUDA_VISIBLE_DEVICES=2 python run_strqa.py  --model-name meta-llama/Llama-2-7b-hf  --data-path Data/StrategyQA --output-path output-path.json --num-gpus 1 --decoding_method SLED --evolution_rate 1.75 --evolution_scale 5

CUDA_VISIBLE_DEVICES=2 python run_gsm8k.py  --model-name meta-llama/Llama-2-7b-hf  --data-path Data/gsm8k_test --output-path output-path.json --num-gpus 1 --decoding_method SLED --evolution_rate 2 --evolution_scale 10
```
