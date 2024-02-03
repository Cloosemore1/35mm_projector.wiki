## Introduction
The audio codec used on DTS CD-ROMs is apt-X100, an ADPCM codec originally developed by Dr. Stephen Smyth for his doctoral thesis at the Queen's University, Belfast, and later brought to market by Audio Processing Technologies, Ltd. This wiki page will document the workings of the codec, with a focus on the decoder portion as it pertains to the development of an open-source DTS playback component.

Relevant documentation, including AES conference papers, patents, and Dr. Smyth's thesis are included in this repository for additional reference, and will be cited here as referenced.

## apt-X100 Decoder
The apt-X100 algorithm is a sub-band ADPCM codec with a fixed 4:1 compression ratio. In the cinema implementation, it converts 16-bit, 44.1kHz PCM audio into 16-bit ADPCM codewords at 11.025kHz. A diagram of the decoder process is shown below:

<img width="430" alt="Screenshot 2024-02-02 at 10 02 11 PM" src="https://github.com/Cloosemore1/35mm_projector/assets/60021392/e4e07eab-634f-477f-b853-8186c0738672">

Where 1/Q is an inverse backward adaptive quantizer, ∆ is the quantizer step size adaptor, and P is a backward adaptive predictor.

The first step in the decoding process is the demultiplexing of the 16-bit codeword. At the encoder, the original PCM signal was split via a QMF into 4, equal width sub-bands of 0-5.5kHz, 5.5-11kHz, 11-16.5kHz, and 16.5-22kHz. These sub-bands can then be sampled at one quarter the original sampling rate due to the band limitation of each sub-band. The four sub-bands go through the encoding process, and the ADPCM codewords generated from each band are multiplexed into a single, 16-bit word transmitted at 11.025kHz. In apt-X100, the bit allocation for each sub-band is fixed at 8 bits for the low, 4 bits for the middle-low, and 2 bits for the 2 highest sub-bands. These sub-band codewords are then demultiplexed out of the 16-bit word by the decoder.

After the original sub-band codewords are retrieved, 

