**This page describes Windows installation.
[To install on Linux, see this page.](https://github.com/sd-webui/stable-diffusion-webui/wiki/Linux-Automated-Setup-Guide)
[To install on Colab, see Altryne's notebook.](https://github.com/altryne/sd-webui-colab)**

# Windows - step by step Installation guide 
> Big thanks to Arkitecc#0339 from the Stable Diffusion discord for the original guide (support them [here](https://ko-fi.com/arkitecc))

# Initial Setup 

## Pre requisites

### Install Git & Miniconda :

* https://gitforwindows.org/ Download this, and accept all of the default settings it offers except for the default editor selection. Once it asks for what the default editor is, most people who are unfamiliar with this should just choose Notepad because everyone has Notepad on Windows.

![CleanShot 2022-08-31 at 16 29 48@2x](https://user-images.githubusercontent.com/463317/187796320-e6edbb39-dff1-46a2-a1a1-c4c1875d414c.jpg)
 

* Download Miniconda3:
 [https://repo.anaconda.com/miniconda/Miniconda3-latest-Windows-x86_64.exe](https://repo.anaconda.com/miniconda/Miniconda3-latest-Windows-x86_64.exe) Get this installed so that you have access to the Miniconda3 Prompt Console.

* Open Minconda3 Prompt from your start menu after it has been installed

## Cloning the repo

Type `git clone https://github.com/sd-webui/stable-diffusion-webui.git` into the prompt. 

This will create the `stable-diffusion-webui` directory in your Windows user folder. 
![CleanShot 2022-08-31 at 16 31 20@2x](https://user-images.githubusercontent.com/463317/187796462-29e5bafd-bbc1-4a48-adc8-7eccc174cb62.jpg)

--- 

Once a repo has been cloned, updating it is as easy as typing `git pull` inside of Miniconda when in the repo’s topmost directory downloaded by the clone command. Below you can see I used the `cd` command to navigate into that folder.
 
![CleanShot 2022-08-31 at 16 36 34@2x](https://user-images.githubusercontent.com/463317/187796970-db94402f-717b-43a8-9c85-270c0cd256c3.jpg)


* Next you are going to want to create a Hugging Face account: [https://huggingface.co/](https://huggingface.co/) 


* After you have signed up, and are signed in go to this link and click on Authorize: [https://huggingface.co/CompVis/stable-diffusion-v-1-4-original](https://huggingface.co/CompVis/stable-diffusion-v-1-4-original)  


* After you have authorized your account, go to this link to download the model weights for version 1.4 of the model, future versions will be released in the same way, and updating them will be a similar process : 
 [https://huggingface.co/CompVis/stable-diffusion-v-1-4-original/resolve/main/sd-v1-4.ckpt](https://huggingface.co/CompVis/stable-diffusion-v-1-4-original/resolve/main/sd-v1-4.ckpt)
 



* Download the model into this directory: `C:\Users\<username>\stable-diffusion-webui\models\ldm\stable-diffusion-v1`


* Rename `sd-v1-4.ckpt` to `model.ckpt` once it is inside the stable-diffusion-v1 folder.
 

* Since we are already in our stable-diffusion-webui folder in Miniconda, our next step is to create the environment Stable Diffusion needs to work. 


* _(Optional)_ If you already have an environment set up for an installation of Stable Diffusion named ldm open up the `environment.yaml` file in `\stable-diffusion-webui\` change the environment name inside of it from `ldm` to `ldo`

## Setting up the environment 

* create the Conda environment with `conda env create -f environment.yaml`

* Wait for it to process, this could take some time. Eventually it’ll look like this:
 
![CleanShot 2022-08-31 at 16 39 59@2x](https://user-images.githubusercontent.com/463317/187797369-2b6246f5-950c-4072-91b2-d451e9d59465.jpg)

### Optional additional models 

There are three more models that we need to download in order to get the most out of the functionality offered by HLKY. (next versions will do this automatically)

* The first of which is **GFPGAN**, a model that HLKY takes advantage of in order to _(optionally)_ help improve the look of generated faces. 

* Download the model from [here](https://github.com/TencentARC/GFPGAN/releases/download/v1.3.0/GFPGANv1.3.pth) and save it into this folder: `\stable-diffusion-webui\src\gfpgan\experiments\pretrained_models`
 
* The next two models are for **RealESRGAN** an upscaling model that you can _(optionally)_ use to upscale your generations by 4x their original resolution.  


* Download the models from [here](https://github.com/xinntao/Real-ESRGAN/releases/download/v0.1.0/RealESRGAN_x4plus.pth) and [here](https://github.com/xinntao/Real-ESRGAN/releases/download/v0.2.2.4/RealESRGAN_x4plus_anime_6B.pth) and save them both into this folder:  `\stable-diffusion-webui\src\realesrgan\experiments\pretrained_models`
 
* Next, in the `\stable-diffusion-webui\` folder, you’ll see a file named `webui.cmd` 

* **webui.cmd is the main script you'll always run**. After it finishes initializing it’ll spit out a localhost link: [http://localhost:7860](http://localhost:7860) that you can copy and paste into your web browser to start dreaming with! 

![CleanShot 2022-08-31 at 16 44 05@2x](https://user-images.githubusercontent.com/463317/187797939-65dbd9b0-ffaf-4cef-ad1a-da9a27bc1b26.jpg)


* Images created with the web interface will be saved to `\stable-diffusion-webui\outputs\` in their respective folders alongside `.yaml` text files with all of the details of your prompts for easy referencing later. Images will also be saved with their seed and numbered so that they can be cross referenced with their `.yaml` files easily. 
