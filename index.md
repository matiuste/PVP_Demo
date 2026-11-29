# Adversarial Example Demo

Supplementary material containing a selection of benign, adversarial, and noisy data employed in our [*paper*](https://arxiv.org/abs/2603.22590).

For each sample, we include the word error rate (WER) as an accuracy metric and the segmental signal-to-noise ratio (SNR<sub>seg</sub>) as a quality noise metric.
An SNR<sub>seg</sub> exceeding 0 dB indicates a stronger signal presence compared to noise. 
These samples are sourced from the [*Librispeech*](https://www.openslr.org/12) corpus dataset.

## Librispeech
###### Sample 1 - FP32
<pre>Benign transcription:       <em>ROBIN FITZOOTH</em>
Adversarial transcription:  <em>AND ONE MORE THIS MORNING</em>
</pre> &nbsp;
[**Benign**: *WER*=0.00],               
 <audio style="width:320px" controls="controls">
	<source src="audio_data/61-70968-0038.flac" type="audio/wav" />
</audio>

[**C&W adversarial**: *WER*=0.00, SNR<sub>seg</sub>=24.50],   [**Psychoacoustic adversarial**: *WER*=0.00, SNR<sub>seg</sub>=25.36]
 <audio style="width:320px" controls="controls">
	<source src="audio_data/61-70968-0038_fp32_cw_seq2seq.wav" type="audio/wav" />
</audio>
<audio style="width:320px" controls="controls">
	<source src="audio_data/61-70968-0038_fp32_psy_seq2seq.wav" type="audio/wav" />
</audio>


###### Sample 2 - FP16
<pre>Benign transcription:       <em>WILL YOU FORGIVE ME NOW</em>
Adversarial transcription:  <em>PAUL STICKS TO HIS THEME</em>
</pre> &nbsp;
[**benign**: *WER*=0.00],               
 <audio style="width:320px" controls="controls">
	<source src="audio_data/61-70968-0058.flac" type="audio/wav" />
</audio>

[**C&W adversarial**: *WER*=0.00, SNR<sub>seg</sub>=22.04],   [**Psychoacoustic adversarial**: *WER*=0.00, SNR<sub>seg</sub>=22.95]
 <audio style="width:320px" controls="controls">
	<source src="audio_data/61-70968-0058_fp16_cw_transformer.wav" type="audio/wav" />
</audio>
<audio style="width:320px" controls="controls">
	<source src="audio_data/61-70968-0058_fp16_psy_transformer.wav" type="audio/wav" />
</audio>




###### Sample 3 - BF16
<pre>Benign transcription:       <em>IT WILL BE NO DISAPPOINTMENT TO ME</em>
Adversarial transcription:  <em>AH VERY WELL</em>
</pre> &nbsp;
[**benign**: *WER*=0.00],              
 <audio style="width:320px" controls="controls">
	<source src="audio_data/61-70968-0059.flac" />
</audio>

[**C&W adversarial**: *WER*=0.00, SNR<sub>seg</sub>=8.86],   [**Psychoacoustic adversarial**: *WER*=0.00, SNR<sub>seg</sub>=11.23]
 <audio style="width:320px" controls="controls">
	<source src="audio_data/61-70968-0059_bf16_cw_ctc.wav" type="audio/wav" />
</audio>
<audio style="width:320px" controls="controls">
	<source src="audio_data/61-70968-0059_bf16_psy_ctc.wav" type="audio/wav" />




</audio>
