**This guide is for Auto1111/Forge WebUI on Paperspace and RunPod**

## Table of Contents
* [Tips](#tips)
* [Change the value of options](#change-the-value-of-options)
1. [Requirements ](#1-requirements)  
   1.1. [Initialization](#11-initialization)  
   1.2. [WebUI Settings](#12-webui-settings)  
   1.3. [Temporary Storage Settings (Paperspace Only)](#13-temporary-storage-settings-paperspace-only)  
2. [WebUI Extensions](#2-setup-web-ui)  
   * [Extensions](#extensions)  
   * [Install from URLs](#install-from-urls)
3. [Launch WebUI](#3-launch-webui)  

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

* `option = []`  
Fill the bracket with strings enclosed in single quotation marks `'`, separated by commas `,`  
Example : 
```python
other_extensions = [  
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
webUI.username = 'user'
webUI.password = 'password'
```  

<br>

## 1. Requirements  
### 1.1. Initialization  
Contains functions and data needed to run all cells in the notebook. **Required every time you want to use the notebook** or more precisely when the kernel starts running. If the kernel is shut down or restarted, then this cell must be executed again.

### 1.2. WebUI Settings  
Install required dependencies. Most dependencies have been installed inside the docker image, especially large dependencies like Pytorch. So, this shouldn't take long. **Required every time you start the machine**.

### 1.3. Temporary Storage Settings (Paperspace Only)  
Create a shared storage directory. Shared storage stores models, embeddings, loRA, upscaler, VAE, outputs and configs. Shared storage can be used across notebooks in a project. I**t only needs to be run once the first time you use this notebook.  

<br>

## 2. WebUI Extensions
Install/Update Stable Diffusion Web UI/Forge. **It only needs to be run once the first time you use this notebook.** Run it again to update the Web UI if there is a new version.  

### 2.2. Extensions
You can choose any extensions you want to install before launching webui. There are pre-installed extensions that will be installed automatically and several popular extensions that may be useful for you. To install an extension, just change the extension value from `boolean[0]` to `boolean[1]`. As for SD Web UI Forge, since that is a fork of Stable Diffusion Web UI, some extensions might not work properly. If you find any extension error, please report it to me on github.  

### Install Extensions from URLs**  
You can install other extensions yourself by copying the github repository URL into bracket of `otherExtensions`.  
* `update_exts`  
If you want to update built-in and selected extensions, change this option to `boolean[1]`.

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
* Authentication  
When you launch a Web UI on the internet, anyone can access it freely which can be harmful. It's recommended to enable authentication for security reasons.  
```python
webUI.username = 'your_username'
webUI.password = 'your_password'
```
* CORS (optional)  
To bypass CORS policy. Write URLs with `https://` inside `cors`. Separate them with commas.  
Example : 
```python
webUI.cors = 'https://huchenlei.github.io,https://ffxvs.github.io'
```