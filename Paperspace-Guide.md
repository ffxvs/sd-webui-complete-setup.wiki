Because Jupyterlab doesn't have a custom UI like Google Colab, to change value of the options we have to change them directly in the code. It looks complicated, but it's not difficult at all.  

**<font color="red">🔴 DO NOT CHANGE ANY CODE BELOW THE ####### LINE</font>**  

## Table of Contents
* [Tips](#tips)
* [Change the value of options](#change-the-value-of-options)
* [Check for Updates](#check-for-updates)
1. [Requirements ](#1-requirements)  
  1.1. [Function and Data](#11-function-and-data)  
  1.2. [Dependencies](#12-dependencies)  
  1.3. [Shared Storage](#13-shared-storage)  
2. [Setup Webui](#2-setup-webui)  
  2.1. [Webui](#21-webui)   
  2.2. [Extensions](#22-extensions)  
3. [Models](#3-models)  
4. [LoRA, Embedding, Upscaler and VAE](#4-lora-embedding-upscaler-and-vae)  
5. [Launch Webui](#5-launch-webui)  
6. [Zip Outputs](#6-zip-outputs)

***

### Tips
* Use the triangle arrow button to the left of the cell title to show/hide the cell contents to make scrolling easier.
* Use the Table of Contents in the left sidebar for easier navigation.
* You can open the links provided for each model name, extension, or other resources to see more details.
* Run cell with the play button in the toolbar.
* Wait for the cell to finish executing until the **Completed message in green box** appears in the output.
* Clear the output with `Clear Outputs` or `Clear All Outputs` in the right click context menu.

<br>

### Change the value of options
When using this notebook you will often encounter several types of options whose values can be changed.

* `option = boolean[*]`  
Boolean contains two values, **False** and **True**  
**False** : `boolean[0]`  
**True**  : `boolean[1]`  
Example : 
```python
darkTheme = boolean[1]
```  

***

* `option = []`  
Fill the bracket with strings enclosed in single quotation marks `'`, separated by commas `,`  
Example : 
```python
otherExtensions = [  
     'https://github.com/Bing-su/adetailer',  
     'https://github.com/continue-revolution/sd-webui-animatediff'  
]  
```

***

* `option = ''`  
Write string inside the single quotation marks `' '`  
Example : 
```python
ngrokToken = 'your_ngrok_token'
```  

***

* `modelName = modelNameVersions[0]`  
Fill in the value based on the model versions provided in `modelNameVersions`, ordered from left to right, starting from `0`  
Example :   
```python
modelNameVersions = ['Select version...', 'v1', 'v2']
modelName = modelNameVersions[1]  # select version v1 from modelNameVersions
```

<br>

### Check for Updates
Check the latest version of the notebook. If a new version is found, a download button will appear. Check the root directory to see the download.

<br>

## 1. Requirements  
### 1.1. Function and Data  
Contains functions and data needed to run all cells in the notebook. **Required every time you want to use the notebook** or more precisely when the kernel starts running. If the kernel is shut down or restarted, then this cell must be executed again.

* `civitaiToken`  
Required to download models that require login. Sign up to [civitai.com](https://civitai.com), then go to [account settings](https://civitai.com/user/account). Scroll to API Keys then add API key. Save your API key somewhere. Copy it to `civitaiToken`. Example :  
```python
civitaiToken = 'your_civitai_api_key'
```

### 1.2. Dependencies  
Install required dependencies. **Required every time you start the machine**. Takes quite a long time.

* `saveDependencies`  
Save dependencies to the root directory to make installation faster for future use. It will take up about 5GB of space. Change `boolean[0]` to `boolean[1]` to enable.

### 1.3. Shared Storage  
Create a shared storage directory. Shared storage stores models, embeddings, loRA, upscaler, VAE, outputs and configs. Shared storage can be used across notebooks in one project. **It only needs to be run once the first time you use this notebook.**

<br>

## 2. Setup Webui
### 2.1 Webui  
Install Stable Diffusion Webui. **It only needs to be run once the first time you use this notebook.**

### 2.2. Extensions
* **Extension List**  
You can choose any extensions you want to install before launching webui. There are pre-installed extensions that will be installed automatically and several popular extensions that may be useful for you. To install an extension, just change the extension value from `boolean[0]` to `boolean[1]`. To update all extensions change `updateExts` value to `boolean[1]'.

* **Install Extensions from URL**  
You can install other extensions yourself by copying the github repository URL into bracket of `otherExtensions`.  
Example :  
```python
otherExtensions = ['https://github.com/Bing-su/adetailer']
# or
otherExtensions = [
    'https://github.com/Bing-su/adetailer',
    'https://github.com/continue-revolution/sd-webui-animatediff'
]
```

<br>

## 3. Models
You can download several popular models that many people use. Divided into 4 categories, Anime/Cartoon/3D, General Purpose, Realistic, Woman. To download a model, select one of the provided model versions. Model versions are provided in `modelNameVersions`, ordered from left to right, starting from `0`.  
Example :  
```python
dreamShaperVersions = ['Select version...', 'v8', 'v8-inpainting']
dreamShaper = dreamShaperVersions[0]
```
**🔴 DO NOT MODIFY THE AVAILABLE VERSIONS INSIDE THE BRACKET**

`Select version...` : 0 or not downloaded  
`v8` : 1  
`v8-inpainting` : 2  

If we want to download the Dreamshaper version `v8`, change the value of `dreamShaper` to
```python
dreamShaper = dreamShaperVersions[1]
```

### Install Models from URL
If you want to download another model, copy and paste the direct link of the model into bracket of `otherModels`. URLs are enclosed in single quotation marks `'` and separated by commas `,`.  
Example :  
```python
otherModels = ['https://huggingface.co/Lykon/DreamShaper/resolve/main/DreamShaper_8_pruned.safetensors']
# or
otherModels = [
    'https://huggingface.co/Lykon/DreamShaper/resolve/main/DreamShaper_8_pruned.safetensors',
    'https://civitai.com/api/download/models/201259?type=Model&format=SafeTensor&size=pruned&fp=fp16'
]
```

<br>

## 4. LoRA, Embedding, Upscaler and VAE  
### Resources List  
There are several pre-installed resource lists that will be downloaded automatically. There are also several loRA, embedding, upscaler, and VAE available that might be useful for you. To download them, just change their value from `boolean[0]` to `boolean[1]`.

### Install Resources from URL  
To download other resources, copy and paste the direct link into `otherLora` for Lora, `otherEmbeddings` for embedding, `otherUpscaler` for upscaler, and `otherVAE` for VAE. URLs are enclosed in single quotation marks `'` and separated by commas `,`.  
Example :  
```python
otherLora = ['https://huggingface.co/ffxvs/lora-effects/resolve/main/background_details.safetensors']
# or
otherLora = [
    'https://huggingface.co/ffxvs/lora-effects/resolve/main/background_details.safetensors',
    'https://huggingface.co/ffxvs/lora-effects/resolve/main/depth_of_field_slider.safetensors'
]
```

<br>

## 5. Launch Webui  
* `darkTheme` : Enable dark theme by default
* Optimization :  
  * `xformers` : Improve memory consumption and speed signifacantly.
  * `medvram` : Makes the model consume less VRAM by splitting it into three parts. Lowers performance than xformers.
  * For `opt-sdp-attention` and `opt-sdp-no-mem-attention` set directly from webui settings.
* ngrok (optional)  
Proxy for stable connection. Register at [ngrok.com](https://ngrok.com). Open your dashboard, copy your authtoken to `ngrokToken`. Create a free ngrok domain then copy it into `ngrokDomain` without `https://`.
Example :  
```python
ngrokToken = 'your_ngrok_token'
ngrokDomain = 'free-sub-domain.ngrok.free.app'
```
* CORS (optional)  
To bypass CORS policy. Write URLs with `https://` inside `cors`. Separate them with commas.  
Example : 
```python
cors = 'https://huchenlei.github.io,https://ffxvs.github.io'
```

<br>

## 6. Zip Outputs
To download the generated images, the outputs folder will be zipped. Once zipped, outputs.zip is in the `stable-diffusion-webui` directory. Just right click to download.