This guide is for `sd_webui_paperspace.ipynb` and `sd_webui_forge_paperspace.ipynb`.

Because Jupyterlab doesn't have an input form like Google Colab, to change value of the options we have to change them directly in the code. It looks complicated, but it's not difficult at all.  

**<font color="red">🔴 DO NOT CHANGE ANY CODE BELOW THE ####### LINE</font>**  

## Table of Contents
* [Tips](#tips)
* [Change the value of options](#change-the-value-of-options)
* [Check for Updates](#check-for-updates)
1. [Requirements ](#1-requirements)  
  1.1. [Variables and Functions](#11-variables-and-functions)  
  1.2. [Dependencies](#12-dependencies)  
  1.3. [Shared Storage](#13-shared-storage)  
2. [Setup Web UI](#2-setup-web-ui)  
  2.1. [Web UI](#21-web-ui)  
  2.2. [Extensions](#22-extensions)  
3. [Launch Web UI](#3-launch-web-ui)  

***

### Tips
* Use the triangle arrow button to the left of the cell title to show/hide the cell contents to make scrolling easier.
* Use the Table of Contents in the left sidebar for easier navigation.
* You can open the links provided for each model name, extension, or other resources to see more details.
* Run cell with the play button in the toolbar or hotkey `shift`+`enter`.
* Wait for the cell to finish executing until the **Completed message in green box** appears in the output.
* Clear the output with `Clear Cell Outputs` or `Clear Outputs of All Cells` in the right click context menu.  
* To download images you generated, right click on the `outputs` folder then click `Download as an Archive`.  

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
# Enable Dark theme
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
# Install Adetailer and AnimateDiff extensions
```

***

* `option = ''`  
Write string inside the single quotation marks `' '`  
Example : 
```python
ngrokToken = 'your_ngrok_token'
# User ngrok token
```  

<br>

### Check for Updates
Check the latest version of the notebook. If a new version is found, a download button will appear. Check the root directory to see the download.

<br>

## 1. Requirements  
### 1.1. Variables and Functions  
Contains functions and data needed to run all cells in the notebook. **Required every time you want to use the notebook** or more precisely when the kernel starts running. If the kernel is shut down or restarted, then this cell must be executed again.

### 1.2. Dependencies  
Install required dependencies. Most dependencies have been installed inside the docker image, especially large dependencies like Pytorch. So, this shouldn't take long. **Required every time you start the machine**.

### 1.3. Shared Storage  
Create a shared storage directory. Shared storage stores models, embeddings, loRA, upscaler, VAE, outputs and configs. Shared storage can be used across notebooks in a project. I**t only needs to be run once the first time you use this notebook.**  

<br>

## 2. Setup Web UI
### 2.1 Web UI  
Install/Update Stable Diffusion Web UI/Forge. **It only needs to be run once the first time you use this notebook.** Run it again to update the Web UI if there is a new version.  
* `updateWebui` (only for Forge)  
Since Forge still doesn't have fixed versioning, you can update the Web UI to get newer commits.

* `Temporary Storage`  
On Paperspace's Pro plan, you will be given 15GB of free storage. More than that, you will be charge $0.29/GB/month. To avoid that, you can use this feature to store some resources (especially large models like SDXL and controlNet) in the temporary storage. When you stop the machine, all resources stored in temporary storage will be deleted. You can easily switch between shared storage and temporary storage by change their value. But when switching storage, all models in the directories you selected will be deleted and you need to download them again.
  * `temp_sd15_models` : SD v1.5 models
  * `temp_sdxl_models` : SDXL models
  * `temp_controlnet_sd15` : ControlNet SD v1.5 models
  * `temp_controlnet_sdxl` : ControlNet SDXL models
  * `temp_preprocessor` : ControlNet preprocessor/annotator

### 2.2. Extensions
You can choose any extensions you want to install before launching webui. There are pre-installed extensions that will be installed automatically and several popular extensions that may be useful for you. To install an extension, just change the extension value from `boolean[0]` to `boolean[1]`. As for SD Web UI Forge, since that is a fork of Stable Diffusion Web UI, some extensions might not work properly. If you find any extension error, please report it to me on github.  
* `updateExts`  
If you want to update built-in and selected extensions, change this option to `boolean[1]`.

* **Install Extensions from URLs**  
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

## 3. Launch Web UI  
* `darkTheme` : Enable dark theme by default
* Authentication  
When you launch a Web UI on the internet, anyone can access it freely which can be harmful. It's recommended to enable authentication for security reasons.  
```python
username = 'your_username'
password = 'your_password'
```
* Optimization :  
  * `xformers` is already installed.
  * For `opt-sdp-attention` and `opt-sdp-no-mem-attention` set directly from Web UI settings.
* ngrok (optional)  
Proxy for stable connection and static url. One of the advantages of having a static url is that you can use [State extensions](https://github.com/ilian6806/stable-diffusion-webui-state) properly because the parameters are stored in the subdomain that do not change. Register at [ngrok.com](https://ngrok.com). Open your dashboard, copy your authtoken to `ngrokToken`. Create a free ngrok domain then copy it into `ngrokDomain` without `https://`.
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