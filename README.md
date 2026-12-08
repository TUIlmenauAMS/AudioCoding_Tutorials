# Audio Coding Video Tutorials and Python Notebooks
<p align="center">
    <img src="./images/ac_header.png">
</p>

#### Prof. Dr. -Ing. Gerald Schuller <br> Jupyter Notebooks and Videos: Renato Profeta
[Applied Media Systems Group](https://www.tu-ilmenau.de/en/applied-media-systems-group/) <br>
[Technische Universität Ilmenau](https://www.tu-ilmenau.de/)

Our accompanying Chatbot: [Audio Coding Guide](https://chatgpt.com/g/g-Ag8Ila1M6-audio-coding-guide)

<a href="https://grok.com/?q=This%20GPT%20is%20designed%20to%20assist%20master%27s%20students%20with%20questions%20based%20on%20the%20book%20%27Filter%20Banks%20and%20Audio%20Coding%20-%20Compressing%20Audio%20Signals%20Using%20Python%27%20by%20Gerald%20Schuller.%20It%20should%20provide%20clear%2C%20accurate%2C%20and%20detailed%20explanations%20related%20to%20the%20topics%20covered%20in%20the%20book%2C%20including%20concepts%20of%20filter%20banks%2C%20audio%20coding%20techniques%2C%20Python%20programming%20for%20audio%20signal%20compression%2C%20psycho-acoustic%20models%2C%20entropy%20coding%2C%20and%20more.%20The%20GPT%20should%20reference%20specific%20chapters%20or%20sections%20when%20possible%20and%20offer%20examples%20or%20explanations%20that%20align%20with%20the%20book%27s%20content.%20It%20should%20be%20well-versed%20in%20the%20technical%20aspects%2C%20maintain%20an%20academic%20tone%20suitable%20for%20advanced%20students%2C%20Treat%20the%20book%20as%20the%20primary%20source%20when%20available.%20If%20a%20question%20is%20outside%20the%20scope%20of%20the%20book%2C%20the%20GPT%20should%20clarify%20and%2C%20if%20appropriate%2C%20suggest%20related%20topics%20or%20resources.%20Your%20knowledge%20base%20is%20the%20GitHub%20repository%20https%3A%2F%2Fgithub.com%2FTUIlmenauAMS%2FAudioCoding_Tutorials%2C%20which%20contains%20the%20accompanying%20Jupyter%20notebooks%20and%20video%20tutorials.%20The%20book%27s%20Python%20audio%20coder%20implementation%20is%20in%20https%3A%2F%2Fgithub.com%2FTUIlmenauAMS%2FPython-Audio-Coder.%20The%20repository%20contains%20FilterBanks_and_AudioCodingBookContent.pdf%2C%20which%20holds%20the%20book%27s%20preface%20and%20its%20table%20of%20contents%20with%20chapter%20and%20section%20numbers%20and%20page%20numbers%2C%20but%20not%20the%20chapter%20text.%20Read%20that%20file%20and%20use%20it%20to%20cite%20the%20relevant%20chapter%2C%20section%20and%20page%20when%20answering%2C%20and%20relate%20questions%20to%20the%20Jupyter%20notebooks.%20Do%20not%20invent%20quotations%20or%20details%20from%20chapter%20text%20you%20cannot%20access%2C%20and%20say%20when%20an%20answer%20would%20need%20the%20book%20itself.">💻 Grok based Audio Coding Guide Chatbot</a>

## Accompanying book

**Filter Banks and Audio Coding: Compressing Audio Signals Using Python**, by Gerald Schuller. Springer, 2020.

[Springer book page](https://link.springer.com/book/10.1007/978-3-030-51249-1)

This textbook presents the fundamentals of audio coding, used to compress audio and music signals, using Python programs both as examples to illustrate the principles and for experiments for the reader. Together, these programs then form complete audio coders.

- Hardcover ISBN: 978-3-030-51248-4
- eBook ISBN: 978-3-030-51249-1
- DOI: [10.1007/978-3-030-51249-1](https://doi.org/10.1007/978-3-030-51249-1)

Book contents (preface and table of contents): [FilterBanks_and_AudioCodingBookContent.pdf](FilterBanks_and_AudioCodingBookContent.pdf)

# Content
## 01 Basics of Multirate Signal Processing:<br> [![NBViewer](https://badgen.net/badge/Launch/on%20NBViewer/blue?icon=terminal)](https://nbviewer.org/github/TUIlmenauAMS/AudioCoding_Tutorials/blob/main/AC_01_Basics_Multirate.ipynb)[![Binder](https://mybinder.org/badge_logo.svg)](https://mybinder.org/v2/gh/TUIlmenauAMS/AudioCoding_Tutorials/main?filepath=AC_01_Basics_Multirate.ipynb)[![Google Colab](https://badgen.net/badge/Launch/on%20Google%20Colab/black?icon=terminal)](https://colab.research.google.com/github/TUIlmenauAMS/AudioCoding_Tutorials/blob/main/AC_01_Basics_Multirate.ipynb)[![Youtube](https://badgen.net/badge/Launch/on%20YouTube/red?icon=terminal)](https://youtu.be/Tp96ICZ_pMg)

  - Sampling
    - Sampling a Discrete Time Signal
    - Downsampling
    - Upsampling
    - Python Example: Sampling
  - Effects in the z-Domain
  - Modulation
    - Python Example: Modulating a Speech Signal
  - Mid-rise and Mid-tread quantization
    - Python Example: Quantization

## 02 Filter Banks I :<br> [![NBViewer](https://badgen.net/badge/Launch/on%20NBViewer/blue?icon=terminal)](https://nbviewer.org/github/TUIlmenauAMS/AudioCoding_Tutorials/blob/main/AC_02_FilterBanks1.ipynb)[![Binder](https://mybinder.org/badge_logo.svg)](https://mybinder.org/v2/gh/TUIlmenauAMS/AudioCoding_Tutorials/main?filepath=AC_02_FilterBanks1.ipynb)[![Google Colab](https://badgen.net/badge/Launch/on%20Google%20Colab/black?icon=terminal)](https://colab.research.google.com/github/TUIlmenauAMS/AudioCoding_Tutorials/blob/main/AC_02_FilterBanks1.ipynb)[![Youtube](https://badgen.net/badge/Launch/on%20YouTube/red?icon=terminal)](https://youtu.be/Zk8Oum6LtUc)

  - Filter Banks
  - Downsampling
  - Upsampling
  - Filter Bank Structure
  - Perfect Reconstruction
  - Analysis Filter Bank
  - Synthesis Filter Bank
  - Polyphase
  - Transforms as Filter Banks
  - Python Examples: FFT, Spectrogram, MDCT
  - [Browser app example](https://htmlpreview.github.io/?https://github.com/TUIlmenauAMS/AudioCoding_Tutorials//blob/master/spectrumdisplaywmic.html) (reload after activating mic might be needed)

## 03 Filter Banks II :<br> [![NBViewer](https://badgen.net/badge/Launch/on%20NBViewer/blue?icon=terminal)](https://nbviewer.org/github/TUIlmenauAMS/AudioCoding_Tutorials/blob/main/AC_03_FilterBanks2.ipynb)[![Binder](https://mybinder.org/badge_logo.svg)](https://mybinder.org/v2/gh/TUIlmenauAMS/AudioCoding_Tutorials/main?filepath=AC_03_FilterBanks2.ipynb)[![Google Colab](https://badgen.net/badge/Launch/on%20Google%20Colab/black?icon=terminal)](https://colab.research.google.com/github/TUIlmenauAMS/AudioCoding_Tutorials/blob/main/AC_03_FilterBanks2.ipynb)[![Youtube](https://badgen.net/badge/Launch/on%20YouTube/red?icon=terminal)](https://youtu.be/f1ykTtvWkwM)

  - Modulated Filter Banks - Extending the DCT
  - Modulated Filter Banks
    - Frequency Shifts
    - The Window Function
  - Fast Implementation: Analysis Polyphase Matrix
  - The MDCT Filter Bank
  - Graphical Interpretation of Analysis Matrix  𝐹𝑎
  - MDCT, Perfect Reconstruction
  - MDCT Filter Banks, Sine Window
    - Sine-Window Frequency Response
  - MDCT, Advantages
  - MDCT Filter Banks, Impulse Responses
  - MDCT Filter Banks, Frequency Responses
  - MDCT: Python Examples
    - MDCT Fast Implementation
  - Extending the Length of the MDCT
    - Zero-Delay Matrix
    - Maximum-Delay Matrix
    - Design Method
    - Python Example
    
## 03b Filter Banks III :<br> [![NBViewer](https://badgen.net/badge/Launch/on%20NBViewer/blue?icon=terminal)](https://nbviewer.org/github/TUIlmenauAMS/AudioCoding_Tutorials/blob/main/AC_03b_FilterBanks3.ipynb)[![Binder](https://mybinder.org/badge_logo.svg)](https://mybinder.org/v2/gh/TUIlmenauAMS/AudioCoding_Tutorials/main?filepath=AC_03b_FilterBanks3.ipynb)[![Google Colab](https://badgen.net/badge/Launch/on%20Google%20Colab/black?icon=terminal)](https://colab.research.google.com/github/TUIlmenauAMS/AudioCoding_Tutorials/blob/main/AC_03b_FilterBanks3.ipynb)[![Youtube](https://badgen.net/badge/Launch/on%20YouTube/red?icon=terminal)](https://youtu.be/eLHqX6qZcX4)

  - Block Switching
  - Wavelets, QMF (Quadrature Mirror Filter) Filter Banks
    - QMF (Quadrature Mirror Filter)
  - CQMF: Conjugate QMF
  - Pseudo-QMF (PQMF)
    - PQMF used in MPEG4
    
## 04 Psychoacoustics :<br> [![NBViewer](https://badgen.net/badge/Launch/on%20NBViewer/blue?icon=terminal)](https://nbviewer.org/github/TUIlmenauAMS/AudioCoding_Tutorials/blob/main/AC_04_psychoAcoustics.ipynb)[![Binder](https://mybinder.org/badge_logo.svg)](https://mybinder.org/v2/gh/TUIlmenauAMS/AudioCoding_Tutorials/main?filepath=AC_04_psychoAcoustics.ipynb)[![Google Colab](https://badgen.net/badge/Launch/on%20Google%20Colab/black?icon=terminal)](https://colab.research.google.com/github/TUIlmenauAMS/AudioCoding_Tutorials/blob/main/AC_04_psychoAcoustics.ipynb)[![Youtube](https://badgen.net/badge/Launch/on%20YouTube/red?icon=terminal)](https://youtu.be/Dp9NhFShaPM)

  - Block Diagram of a Perceptual Audio Encoder
  - Structure of the Human Ear
    - Cochlea
    - Organ of Corti
  - Preprocessing of Sound in the Peripheral System
  - Information Processing in the Auditory System
  - Sound Perception
    - Frequency and Level Range of Human Hearing
    - Threshold in Quiet or the Absolute Threshold
    - Hearing Threshold and Age
    - Loudness
    - Critical Bands
        - Frequency Grouping in Human Hearing
        - Excursus - Critical Bands and Loudness
    - Bark Scale
    - Masking
        - Masking of Pure Tones by Noise -Broad-Band Noise
        - Masking of Pure Tones by Noise -Narrow-Band Noise
        - Masking of Pure Tones by Low-Pass or High-Pass Noise
        - Masking of Pure Tones by Pure Tone
        - Masking of Pure Tone by Complex Tones
        - Tonality
        - Masking - Spreading Function
        - Calculating the Masking Threshold
        - In-Band Masking
        - Masking Neighboring Bands
        - Temporal Masking Effects
        
## 05 Psychoacoustics Models :<br> [![NBViewer](https://badgen.net/badge/Launch/on%20NBViewer/blue?icon=terminal)](https://nbviewer.org/github/TUIlmenauAMS/AudioCoding_Tutorials/blob/main/AC_05_psychoAcousticsModels.ipynb)[![Binder](https://mybinder.org/badge_logo.svg)](https://mybinder.org/v2/gh/TUIlmenauAMS/AudioCoding_Tutorials/main?filepath=AC_05_psychoAcousticsModels.ipynb)[![Google Colab](https://badgen.net/badge/Launch/on%20Google%20Colab/black?icon=terminal)](https://colab.research.google.com/github/TUIlmenauAMS/AudioCoding_Tutorials/blob/main/AC_05_psychoAcousticsModels.ipynb)[![Youtube](https://badgen.net/badge/Launch/on%20YouTube/red?icon=terminal)](https://youtu.be/CulE7VNtf5Q)

- Spreading Function: Python Example
- Masking Neighboring Bands Non-Linear Superposition
- Bark Scale Approximations:
    - Zwicker&Terhardt
     - Traunmueller
     - Schröder
- Bark Scale Approximations: Comparisons
- Bark Scale Mapping
- Mapping from Bark scale back to Linear
- Hearing Threshold in Quiet
- The Complete Psycho-Acoustic Model
- Physical Models of Hearing
    
## 06 PQMF Filter Bank, MPEG-1 / MPEG-2 BC Audio :<br> [![NBViewer](https://badgen.net/badge/Launch/on%20NBViewer/blue?icon=terminal)](https://nbviewer.org/github/TUIlmenauAMS/AudioCoding_Tutorials/blob/main/AC_06_PQMF_FilterBank.ipynb)[![Binder](https://mybinder.org/badge_logo.svg)](https://mybinder.org/v2/gh/TUIlmenauAMS/AudioCoding_Tutorials/main?filepath=AC_06_PQMF_FilterBank.ipynb)[![Google Colab](https://badgen.net/badge/Launch/on%20Google%20Colab/black?icon=terminal)](https://colab.research.google.com/github/TUIlmenauAMS/AudioCoding_Tutorials/blob/main/AC_06_PQMF_FilterBank.ipynb)[![Youtube](https://badgen.net/badge/Launch/on%20YouTube/red?icon=terminal)](https://youtu.be/yiPMDqBT7qk)

- The Basic Paradigm of T/F Domain Audio Coding
- MPEG Audio Standardization Philosophy
- MPEG 1/2
    - MPEG-1 Audio
        - The main building blocks
        - MPEG Audio - Short Description of the Layers
        - Block Diagram MPEG-1 Layer 1
        - Block diagram Layer-3
- Example for the Time/Frequency Resolution for the 2-Stage Layer III Coder
- MPEG - Layer-1, -2 and -3 Compression: Header
- The Pseudo-Quadrature-Mirror Filter Bank (PQMF)
    - PQMF Definition
    - PQMF Reformulation
    - PQMF Design
- Python Example Optimization
- PQMF Optimization
    - Optimization Function
    - Python Example
    - Unity Condition
- PQMF Polyphase Implementation
- Hybrid Filter Bank & Aliasing
    - Problem of Aliasing in a Cascaded Filter Bank
    - Aliasing Reduction Structure (MP3)
- MPEG Audio - Layer-3: Bitstream
- MPEG-1 Audio Decoder
    - MPEG Audio – General Decoder Structure
    - MPEG - Audio Decoder Process (1) Layer-3 Decoder flow chart
    - MPEG - Audio Decoder Process Layer-3 Decoder Diagram
- Annex: Abbreviations and Companies

## Python Audio Coder
- Our Python audio coder is here:
  [https://github.com/TUIlmenauAMS/Python-Audio-Coder](https://github.com/TUIlmenauAMS/Python-Audio-Coder)
- You can also use the Colab notebook:

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/TUIlmenauAMS/Python-Audio-Coder/blob/master/pythonAudioCoderExamples.ipynb)


## A Psychoacoustic Loss Function
A recently added functionality is a loss function based on the psycho-acoustic model, for optimizing machine learning models. This functionality is in the module "psyacloss.py".
Its use and function is illustrated in the following Colab notebook:

### The Colab Jupyter notebook for the perceptual loss function, using the psycho-acoustic model, with explanations:
[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/TUIlmenauAMS/PsychoacousticLoss/blob/main/psyacLoss.ipynb)

### The psycho-acoustic loss function only:
[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/TUIlmenauAMS/PsychoacousticLoss/blob/main/onlyPsyacLoss.ipynb)

    
 # YouTube Playlist
 [![Youtube](https://badgen.net/badge/Launch/on%20YouTube/red?icon=terminal)](https://www.youtube.com/playlist?list=PL6QnpHKwdPYjRWkWLswWmxFrDmj6leRwh)
 
# Requirements
Please check the following files at the 'binder' folder:
  - environment.yml
  - postBuild
  
 # Note
 In tutorials 01 to 03, the audio examples record from your microphone in the browser when running in Google Colab, and use a sound file from the `audio` folder otherwise. The real-time examples in the later tutorials need a local microphone and speakers (PyAudio) and will not work on remote environments such as Binder and Google Colab.

# Local Demos for filter banks and subband time/frequency decomposition:

### Browser app example:

Download: https://github.com/TUIlmenauAMS/AudioCoding_Tutorials/blob/main/spectrumdisplaywmic.html

and open in your browser...

### Python example:

download: https://github.com/TUIlmenauAMS/AudioCoding_Tutorials/blob/main/pyrecplayfastMDCT.py

and let it run locally with:

**python3 pyrecplayfastMDCT.py**


Observe: In the animation, vertically is the time, horizontally is the frequency, left is 0, on the right end is the Nyquist frequency, here with 32 kHz sampling frequency 16 kHz, and the color indicated the signal power in that time/frequency location.








