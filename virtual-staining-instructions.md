# VisCy Guide for Virtual Staining Models
This guide provides detailed instructions on how to train and run inference using the VisCy CLI or python scrips for the different virtual staining models: *VSNeuromast*, *VSCyto2D*, and *VSCyto3D*.

## Prerequisites
Ensure you have followed the installation instructions [here](https://github.com/mehta-lab/VisCy/blob/4e24dc9b5fd0d20ddabab554349286c472b43a87/README.md)

**Note:** for all the following tasks you will need to activate the environment:
```
conda activate viscy
```

## VSNeuromast
### Setup
Choose a directory to download the data
```bash
# Create the directory to download the dataset
download_dir= ... # TODO: Change to your choice of directory (i.e /path/to/download)
mkdir -p "$download_dir"

# Navigate to the download directory
cd "$download_dir" || exit
# Download the model weights, configurations, and OME-Zarr dataset 
wget -m -np -nH --cut-dirs=3 -R "index.html*" "https://public.czbiohub.org/comp.micro/viscy/VS_datasets/VSNeuromast"
wget -m -np -nH --cut-dirs=3 -R "index.html*" "https://public.czbiohub.org/comp.micro/viscy/VS_models/VSNeuromast"
```
### Training
To train the *VSNeuromast* model, use the following command:
```bash
cd ./VSNeuromast/timelapse_finetine_1hr_dT_downsample_lr1e-4_45epoch_clahe_v5 #TODO: Navigate to the directory you downloaded the model
viscy fit -c config.yml
```
### Inference
#### CLI
To run inference with the *VSNeuromast* model, use the following command:
```bash
cd ./VSNeuromast #TODO: Navigate to the directory you downloaded the model
viscy predict -c config.yml
```
#### python script
Check out the example [demo_vsneuromast.py](https://github.com/mehta-lab/VisCy/blob/67206784aceef70917d2cb3a953981bc8f831b61/examples/virtual_staining/VS_model_inference/demo_vsneuromast.py)

## VSCyto3D
### Setup
Choose a directory to download the data and run this shell script
```bash
# Create the directory to download the dataset
download_dir= ... # TODO: Change to your choice of directory (i.e /path/to/download)
mkdir -p "$download_dir"

# Navigate to the download directory
cd "$download_dir" || exit
# Download the model weights, configurations, and OME-Zarr dataset 
wget -m -np -nH --cut-dirs=3 -R "index.html*" "https://public.czbiohub.org/comp.micro/viscy/VS_datasets/VSCyto3D"
wget -m -np -nH --cut-dirs=3 -R "index.html*" "https://public.czbiohub.org/comp.micro/viscy/VS_models/VSCyto3D"

```
### Training
To train the *VSCyto3D* model, use the following command:
```bash
cd ./VSCyto3D #TODO: Navigate to the directory you downloaded the model
viscy fit -c config.yml
```
### Inference
#### CLI
To run inference with the *VSCyto3d* model, use the following command:
```bash
cd ./VSCyto3D #TODO: Navigate to the directory you downloaded the model
viscy predict -c config.yml
```
#### python script
Checkout out the example [demo_vscyto3d.py](https://github.com/mehta-lab/VisCy/blob/67206784aceef70917d2cb3a953981bc8f831b61/examples/virtual_staining/VS_model_inference/demo_vscyto3d.py)


## VSCyto2D
### Setup
Choose a directory to download the data
```bash
# Create the directory to download the dataset
download_dir= ... # TODO: Change to your choice of directory (i.e /path/to/download)
mkdir -p "$download_dir"

# Navigate to the download directory
cd "$download_dir" || exit
# Download the model weights, configurations, and OME-Zarr dataset 
wget -m -np -nH --cut-dirs=3 -R "index.html*" "https://public.czbiohub.org/comp.micro/viscy/VS_datasets/VSCyto2D"
wget -m -np -nH --cut-dirs=3 -R "index.html*" "https://public.czbiohub.org/comp.micro/viscy/VS_models/VSCyto2D"
```

### Training

#### Pre-training
```python 
cd ./VSCyto2D #TODO: Navigate to the directory you downloaded the model
python pretrain.py
```
#### Fine-tunning
```python
cd ./VSCyto2D #TODO: Navigate to the directory you downloaded the model
python finetune.py
```
### Inference

#### CLI
To run inference with the *VSCyto3d* model, use the following command:
```bash
viscy predict -c config.yml
```
#### python script
Checkout the example [demo_vscyto2d.py](https://github.com/mehta-lab/VisCy/blob/67206784aceef70917d2cb3a953981bc8f831b61/examples/virtual_staining/VS_model_inference/demo_vscyto2d.py)

## Additional resources
- Checkout the library of virtual staining models [here](https://github.com/mehta-lab/VisCy.wiki/blob/03d643f381922781a7412ed5e921474dbff88c9e/Library-of-virtual-staining-(VS)-Models.md)
- Checkout the demos and other examples [here](https://github.com/mehta-lab/VisCy/blob/f1f0288cab2c27f745ceed6b863773dddd198261/examples/virtual_staining)