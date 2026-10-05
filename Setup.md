To follow along with the workshop, you will need to have Python installed along with a few packages. Below is the instruction for the python distribution used during the workshop, though other distributions should work as well. Note that this workshop uses mamba with mini-forge, to avoid using anaconda after [recent policy changes](https://pydevtools.com/handbook/explanation/is-conda-actually-free/). 

Before starting, download or [clone](https://docs.github.com/en/repositories/creating-and-managing-repositories/cloning-a-repository) the GitHub repository.

### Setting up the environment
- Before starting, download or [clone](https://docs.github.com/en/repositories/creating-and-managing-repositories/cloning-a-repository) the GitHub repository.
- Install miniforge following the instructions [here](https://github.com/conda-forge/miniforge). 
- Create a new environment using `conda create -n ABL_workshop` (you can replace ABL_workshop with any name you prefer)
- Activate the new environment using `conda activate ABL_workshop`
- Install the required packages using `pip install -r /path/to/requirements.txt`

### Getting started with the code
- The workshop follow-along document is written as a [Jupyter Notebook](https://jupyter.org/). Open Jupyter by running `jupyter notebook`. This will open in your default browser.
- In the browser, navigate to the notebook file. The work is divided into 4 notebooks, corresponding to the topics on this wiki: [Segmentation](Segmentation), [Feature Extraction](Feature Extraction), [Classification](Classification), [Postprocessing](Postprocessing)
