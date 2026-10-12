After segmentation the next step is feature extraction. In short, this means that each call gets described in a select number of features. These features may represent clear measures, such as the fundamental frequency or duration of a call. However, in recent years the use of latent features, features extracted using dimensionality reduction techniques, to describes calls has become more popular. The advantage of this is that is unbiased, providing useful features for comparison. However, a downside is the features do not easily map onto recognizable features, making it more difficult to describe calls using these. Depending on the data and the research question, either may be preferable, or you may use both for different parts of your analysis. The workshop will mainly focus on latent feature extraction.

## Manual features
Classical ways of analysing acoustic signals is through analysis of the spectrogram. Here numerous spectral, temporal, and other features may be measured. In some cases, researchers may design custom measures that they believe set different acoustic signals apart, such as the [number of jumps in mouse vocalizations](https://doi.org/10.1242/jeb.239814). See our review for an overview of features used in bioacoustics research.

Features can be extracted using various tools, the most commonly used are:
- [Avisoft-SASLab Pro](https://avisoft.com/sound-analysis/)
- [Raven Pro](https://www.ravensoundsoftware.com/software/raven-pro/)
- [PRAAT](https://www.fon.hum.uva.nl/praat/)

Within Python, there are several packages that can help you with audio analysis. You can see examples of their usage in the `2_feature_extraction` notebook.
- [librosa](https://librosa.org/doc/latest/index.html)
- [parselmouth](https://parselmouth.readthedocs.io/en/stable/)

### Librosa
[Librosa](https://librosa.org/doc/latest/index.html) is a python package well suited for audio analysis. An overview of all feature extraction functions, see the documentation [here](https://librosa.org/doc//1.0.0/api/feature.html). In addition, librosa has functions to [calculate](https://librosa.org/doc//1.0.0/api/spectral.html) and [display](https://librosa.org/doc//1.0.0/api/display.html) various types of spectrograms. It is therefore a very valuable tool in bioacoustic analysis.

### Parselmouth
[Parselmouth](https://parselmouth.readthedocs.io/en/stable/) is the Python port for [PRAAT](https://www.fon.hum.uva.nl/praat/). It allows for many of the same features as librosa, and is especially suited for those already used to working with Praat. As a scientific software developed by bioacousticians, it has all the functions you could possibly need to extract features and analyse your recordings.


## Latent features
Latent features uses machine learning to extract features from data in an unbiased way. For an excellent overview of techniques and practical information, see [Sainburg et al. (2020)](https://doi.org/10.1371/journal.pcbi.1008228), and the practical guide based on it, [Thomas et al. (2022)](https://doi.org/10.1111/1365-2656.13754).

In the workshop, we will focus on autoencoders and UMAP to be able to give a practical demonstration of these. However, there are many more ways of performing dimensionality reduction and latent features extraction. Again, for a comprehensive overview, see [Sainburg et al. (2020)](https://doi.org/10.1371/journal.pcbi.1008228). 
