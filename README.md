# MART \#1731

Official implementation of MART \#1731.

## Installation

```bash
pip install -r requirements.txt
pip install -r requirements_129.txt
```

## Pretrained Models

### Model Weights
- **mm_2b.pth**: Coming soon on HuggingFace 🤗

### Required Components
- **T5 Encoder**: Download from [`google/flan-t5-xl`](https://huggingface.co/google/flan-t5-xl)
- **VAE**: Download [`infinity_vae_d32`](https://huggingface.co/FoundationVision/Infinity/blob/main/infinity_vae_d32.pth)

Place the weights in the `weights/` directory:
```
weights/
├── mm_2b.pth
├── infinity_vae_d32_reg.pth
└── models--google--flan-t5-xl/
```

## Usage

### Training-Free Image Editing (Gradio Demo)

Launch the interactive Gradio app for training-free image editing as described in the paper:

```bash
python gradio_app.py
```

The Gradio interface allows you to:
- Input text prompts for image editing
- Upload custom image(mask)
- Adjust strength parameters for fine-grained control
- Configure CFG scale and temperature


See `gen.py` for a complete inference script.

## License

See [LICENSE](LICENSE) for details.
