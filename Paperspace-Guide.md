Because Jupyterlab doesn't have a custom UI like Google Colab, to change value of the options we have to change them directly in the code. It looks complicated, but it's not difficult at all.  

**<font color="red">!! DO NOT CHANGE ANY CODE BELOW THE `#######` LINE !!</font>**  

### Tips
* Use the triangle arrow button to the left of the cell title to show/hide the cell contents to make scrolling easier.
* Use the Table of Contents in the left sidebar for easier navigation.
* You can open the links provided for each model name, extension, or other resources to see more details.
* Run cell with the play button in the toolbar.
* Wait for the cell to finish executing until the green `Completed` message appears in the output.
* Clear the output with `Clear Cell Output` or `Clear All Outputs` in the right click context menu.

<br>

### Change the value of options
When using this notebook you will often encounter several types of options that can be changed.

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