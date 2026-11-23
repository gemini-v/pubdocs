# tfsep
A time-frequency audio source separation tool.

tfsep takes a multichannel recording, which ostensibly contains two or more separate sources but may have significant acoustic crosstalk between the channels, and separates it into mono recordings, each containing just one of the source signals. tfsep significantly outperforms time domain techniques, particularly when microphone locations are time-variant. tfsep also outperforms Deep Neural Network based single-input source separation algorithms, whilst using a small fraction of the compute resource.

## Dependencies
Dependencies may be installed by running:
```
pip install numpy scipy
```

## Usage
[tfsep.py](tfsep.py) will report usage help if invoked with the `--help` option. By way of example, to separate the recording `dyad.wav` run:
```
python tfsep.py dyad.wav
```

## Input file
The input file must be a WAV file containing two or more channels. It may be at any sample rate, but will be resampled to 22050 Hz for processing, hence bandwidth limited to approximately 10 kHz.

## Output files
Output files contain monophonic, 16-bit PCM encoded, audio at 22050 Hz sample rate. They are named `[ipfile]-[n].wav`, where `ipfile` is the extension stripped name of the input file, and `n` is the channel number.

## Theory of operation
tfsep employs a time-frequency processing pipeline for each channel of the recording.

With reference to Figure 1, incoming sample data $x(t)$ is segmented into $T$ sample frames at intervals of $T/2$ samples and Hanning windowed. Frames are zero padded to $F$ samples and the Fast Fourier Transform computed, yielding $X(t, f)$. The linear-frequency spaced bins of $|X(t, f)|$ are weighted-summed to produce $B$ mel-frequency spaced sub-bands $|X(t, b)|$. The sub-bands are filtered with the binary mask $W(t, b)$, yielding $|Y(t, b)|$. The mel-frequency spaced sub-bands of $|Y(t, b)|$ are weighted-summed to produce $F$ linear-frequency spaced bins $|Y(t, f)|$. Finally, the Inverse Fast Fourier Transform of $|Y(t, f)|$ and $∠X(t, f)$ is computed and the result overlap-added with the previous output frame, yielding $y(t)$.

![figure](assets/timefreq.png)

Figure 1 - Time-frequency processing pipeline

tfsep exploits the inverse square law of acoustic radiation $I=W/4\pi r^2$ and the availability of signals recorded from spatially separated microphones. For a signal closer to a given microphone, its time-frequency bins will have greater magnitude than the corresponding time-frequency bins for (each of) the other microphone(s). A binary mask $W(b)$ can be generated for each of signals, based on a thresholded magnitude ratio. For example, in the two-channel case:

$W_1(t, b)=|X_1(t, b)|/|X_2(t, b)|>ratio$

$W_2(t, b)=|X_2(t, b)|/|X_1(t, b)|>ratio$

With reference to Figure 2, at the limit $ratio=1$ the whole acoustic space is divided into two non-overlapping capture regions. For greater values of $ratio$ the capture regions become spherical subsets of the acoustic space. $ratio$ may be set using the `--ratio` argument to tfsep, which has a default value of 2.0.

![figure](assets/rgnplot.png)

Figure 2 - Planar ($z=0$) cross-section of capture regions for microphones placed at ($x=-0.5,y=0,z=0$) and ($x=0.5,y=0,z=0$)

The time-frequency pipelines operate on frames of approximately 10 ms duration at intervals of approximately 5 ms. This provides sufficient temporal resolution for timely filtering at onsets and offsets. $B=64$ sub-bands provides sufficient mel-frequency resolution for resynthesis with high intelligibility, with $F=1024$ being a suitable linear-frequency counterpart. Figure 3 shows the mel-frequency spectrograms and computed binary masks for a recording made of two speakers wearing lavalier microphones and sitting approximately 1 m apart.

![figure](assets/specplot.png)

Figure 3 - Spectrograms $|X_n(t, b)|$ and masks $W_n(t, b)$

## Known limitations
Since tfsep uses relative amplitude as a discriminator, optimal results are obtained when each channel of the recording system has equal gain. If this is not the case, the capture regions become asymmetric. For large gain deviations and small microphone separations, it may be necessary to gain compensate the channels of the recording. The time-of-flight between the microphones must be less than the frame length of 10 ms, and ideally no more than 5 ms. This places an upper bound on microphone separation of approximately 2 m. The above discussion is a first-order approximation, it assumes isotropic source radiation, omnidirectional microphone sensitivity, and an anechoic space. However, tfsep has proven to perform well in real-world conditions.
