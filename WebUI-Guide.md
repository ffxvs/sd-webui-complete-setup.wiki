**This guide is for Auto1111/Forge WebUI on Paperspace and RunPod**

## Table of Contents
* [Tips](#tips)
* [Change the value of options](#change-the-value-of-options)
* [Updating](#updating)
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

## Updating
To help you understand how the update process works, this project consists of :
1. **Container**, contains the main dependencies to run Stable Diffusion, such as python, pytorch, xformers, cuda, jupyter lab, etc. For RunPod, the container will be updated automatically. While in Paperspace, because Paperspace caches the old container in their server, you have to create a new installation with specific container version. Which means that when there is a new version of the container, you have to update it manually by creating a new installation again. [For more details.](https://github.com/ffxvs/sd-webui-complete-setup/issues/18#issuecomment-2379419924)   
2. **Notebooks**, to install/update WebUI and download the necessary resources. Notebooks will be updated automatically every time you start the machine. When there is a new version, your old notebook will be move to `old-notebooks` directory.
3. **WebUI**, it will be updated every time you run cell `1.1. Initialization` in notebook setup.
4. **Assets**, consists of modules for running notebooks and resource lists when you want to download models and others. Assets are also updated automatically when you start the machine.

<br>

## 1. Requirements  
### 1.1. Initialization  
**Required every time you start the machine/pod** or more precisely when the kernel starts running. If the kernel is shut down or restarted, then this cell must be executed again. This cell will update dependencies, create shared storage, install or update WebUI and download config files.

### 1.2. WebUI Settings  
Manage API Keys, ngrok, custom configs and other settings.
* `CivitAI API Key` : Some models hosted by CivitAI require you to login to download. Create an API key in [CivitAI user settings.](https://civitai.com/user/account)  
* `HuggingFace Token` : If you want to download models from private repository in HuggingFace, you need access token. Create a token in [HuggingFace settings.](https://huggingface.co/settings/tokens)  
* `Ngrok token and domain` : Proxy for stable connection and static url. One of the advantages of having a static url is that you can use [State extensions](https://github.com/ilian6806/stable-diffusion-webui-state) properly because the parameters are stored in the subdomain that do not change. Register at [ngrok](https://ngrok.com), then get your [authtoken](https://dashboard.ngrok.com/get-started/your-authtoken) and create a free [domain.](https://dashboard.ngrok.com/domains)  
* `Custom configs` : Use your own `config.json` and `ui-config.json` and update them independently. The easiest way is to create a repo in GitHub then upload the configs there. After downloading the configs, don't forget to click the save button, otherwise the urls you input will be lost.
* `Auto Update Forge` : Enable or disable the automatic update of Forge. Forge doesn't use tag versioning and updates can come daily. But an update could break something, so this setting might be useful. Default : `enabled`.  
* `Enable Dark Theme` : Enable dark theme for WebUI. Default : `enabled`.  

### 1.3. Temporary Storage Settings (Paperspace Only)  
Store your models, LoRA, controlNet and text encoder in temporary storage. **Settings will persist even if you restart the machine.** Paperspace's Pro give you 15GB of free storage. More than that, you will be charge $0.29/GB/month. To avoid that, you can use this feature to store some resources in the temporary storage. You can easily switch between shared storage and temporary storage. But when switching storage, all files in the selected directories will be deleted and you need to download them again.  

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