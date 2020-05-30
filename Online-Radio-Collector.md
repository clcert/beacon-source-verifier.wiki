
This collector uses the MP3 frames transmitted by an online radio.

## Source Requirements

* **The Online Radio protocol must be MP3**.

* **All users connected to the radio receive the exact same frames sooner or earlier**, so we store a buffer of frames, to check it when we receive the new pulse.

* **The collection process collects exactly 300 frames**. The total number of bytes collected by the source each time could vary because of the padding bits present in MP3 frames.|

## Randomness collection process

* Connect to `RADIO_URL` and save the received frames to a buffer.
* Check the last pulse and extract the metadata and the event.
* Look for the metadata tag into the ordered dict and check that it starts with `PREFIX`
* Check that the event is composed by `FRAMES_NUMBER` frames.
* concatenate the bytes of all the frames and hash them with SHA3_512.

## Parameters History

The following list represents all the historical parameters used by this source

### Initial parameters (still used)

*`RADIO_URL`: Radio URL in MP3
*`FRAMES_NUMBER`: 
*`PREFIX`: "00"