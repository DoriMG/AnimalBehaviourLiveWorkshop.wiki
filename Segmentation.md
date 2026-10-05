Segmentation refers to extracting vocalizations from longer audio recordings. Classically done by hand through annotation, but these days more and more tools become available for automated segmentation. Here you'll find an overview of these tools, and useful links and references.

## Hand segmentation
To start with automated segmentation, you will first need a training set to train your model. This requires hand annotation a portion of your data. Two of useful programs for this are Audacity and Avisoft-SASLab Pro. Some tools, like DeepSqueak, include annotation in their GUI. One thing to watch out for when annotating is your spectrogram settings. Changing the FFT window, the gain and other settings may change what the sounds look like in the spectrogram and where it seems the start and end is. For some more in-depth analysis on this, see [this paper](https://hal.science/hal-05716779v1/file/manuscript_mousetube_dataset_V3.pdf). It is good practice to always also listen to the sounds while annotation.

### Audacity
[Audacity](https://www.audacityteam.org/) is a free audio editing software. It is very useful for annotation through using 'labels'. Simply select the portion of the audio that contains the vocalization and press Ctrl+B. This adds a label for the position of the audio. You can further add text to annotate particular call types. Export the labels to a .txt file for further analysis.

### Avisoft-SASLab
[Avisoft-SASLab](https://avisoft.com/sound-analysis/) is a software created by Avisoft. The paid Pro version is a very powerful tools developed for bioacoustics applications, and provides options to not just annotate, but also measure and analyse sound recordings. A free version is available with lesser capabilities for simpler tasks.

### Raven
[Raven](https://www.ravensoundsoftware.com/software/) is a software created by the Cornell Lab of Ornithology. Again, both a free and paid version is available, with the paid version providing options to annotate, analyse and measure sound recordings. The free version is sufficient for simple tasks, including annotation. 

## Automated segmentation tools
Numerous tools are available for automated segmentation (for an overview of tools and most-used architecture of underlying models see [Stowell (2022)](https://peerj.com/articles/13152/), for a quantative comparison of several tools see [Schwinger (2026)](https://onlinelibrary.wiley.com/doi/full/10.1111/brv.13155)). Each tool has pros and cons, and new tools are continuously developed, either used excisting neural net architectures, like ResNet, or with novel architectures. 

Most tools (with notable exceptions) are based on vision-based machine learning. In short, it trains to recognize target signals in the 2D spectrogram representation of the sound. Usually the recognition is done in discrete windows, which slides over the raw signal to detect wether a signal is present at each time point. Some tools perform the detection effectively in 1D, while others, such as DeepSqueak both locate the time and frequency at which a signal is present.

When selecting a tool, think about what best fits your data, what computing facilities you have access to, and what programming language you're most comfortable with. Find a short overview of some common tools below.

### DeepSqueak
[DeepSqueak](https://www.nature.com/articles/s41386-018-0303-6) is a MATLAB-based tool with a GUI. It was originally built to detect USVs and comes with pre-trained models for mouse and rat USVs. It is relatively easy to set up and use (provided you have MATLAB). This tool uses image recognition to detect vocalizations within the 2D space of the spectrogram. As such it lets you annotate data in 2D (i.e. not just a timepoint, but also the frequencies). It also provides a number of useful analyses built into the GUI, making it a one-stop-shop. The tool can be downloaded from the [GitHub page](https://github.com/DrCoffey/DeepSqueak)

### ANIMAL-SPOT
[ANIMAL-SPOT](https://www.nature.com/articles/s41598-022-26429-y) is an extension of ORCA-SPOT, which was originally made to segment orca vocalizations. ANIMAL-SPOT was trained and tested on multiple species of cetaceans, birds, bats and primates, making it widely applicable. The tool is Python-based and uses torch, and once installed, can be executed with a single command. The tool does require data to be organised in a particular way, but provides an in-depth instruction on the [GitHub](https://github.com/ChristianBergler/ANIMAL-SPOT)

### BirdNET
[BirdNET](https://www.sciencedirect.com/science/article/pii/S1574954121000273) is a tool created by the Cornell Lab of Ornithology. It is specialized in detecting and classifying bird species, and has been trained on thousands of bird species. It comes both with as a packaged [GUI](https://birdnet.cornell.edu/analyzer/) or as [source code](https://github.com/birdnet-team/BirdNET-Analyzer), allowing for command line prompts. 