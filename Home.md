Welcome to the _**botell.ai**_ wiki!

**Setup Instructions**
1. _**botell.ai**_ requires Python. If Python is not already installed on your computer, you can download it here: [https://www.python.org/downloads/](https://www.python.org/downloads/) 
2. We recommend using a virtual environment to manage this program's Python module dependencies. For the purposes of this tutorial, we will be using Anaconda. The download is free on Anaconda's website: [https://www.anaconda.com/](https://www.anaconda.com/). For instructions on Anaconda, consult the Conda documentation [here](https://conda.io/projects/conda/en/latest/index.html)
2. Install Git if it is not already installed on your computer. The download page can be found [here](https://git-scm.com/downloads).
3. Download _**botell.ai**_'s source code. You can clone the repository with Git or download it directly from our GitHub page. To download from Github, navigate to the main directory and click on the "Code" button. Select "Download ZIP" from the dropdown menu. You can then extract the ZIP file and access the source code.
4. Download _**botell.ai**_'s YOLOv8 weights, found here: [weights](https://github.com/AnthroHydro/costiabottles/releases/download/v1.0.0/bottle_weights.pt).
5. Move the .pt files to the same directory/folder as the bottledetector.py file.
6. Create a virtual environment in Anaconda with Python. Open the Anaconda Prompt terminal, enter the command
"conda create -n _**botell.ai**_ python=3.8"
and you will create an environment called _**botell.ai**_. Activate it with the command
"conda activate _**botell.ai**_"
7. Install the required python packages, navigate to the source code folder containing requirements.txt, and run the command "python -m pip install -r requirements.txt". Note that if you are using a Windows machine, you will need Microsoft Visual C++ 14.0 or greater. This can be obtained by adding Visual C++ Build Tools to Microsoft Visual Studio. If you need to install Visual Studio, download it [here](https://visualstudio.microsoft.com/downloads/)
