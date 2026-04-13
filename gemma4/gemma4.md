
conda create -n gemma4 python=3.11 -y
conda activate gemma4

# PyTorch from its own index
pip install torch torchvision torchaudio --index-url https://download.pytorch.org/whl/cu128

# Everything else from PyPI
pip install "transformers>=5.5.0" accelerate pillow opencv-python-headless packaging


python -c "import transformers; print(transformers.__version__)"
python -c "import torch; print(torch.version.cuda); print(torch.cuda.is_available())"
