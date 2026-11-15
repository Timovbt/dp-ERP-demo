# Dareplane VEP/ERP Demo

This repository contains documentation and resources to set up a demo of a simple visualisation of averaged ERP or VEP responses using EEG-data. This setup makes use of the [Dareplane](https://bsdlab.github.io/Dareplane/main.html) platform. A demo can be done with any LSL stream containing EEG data, only ANTNeuro is implemented here, but with modifications to the sampling frequency, selected channels and stream name other amplifiers can also be used. For the mockup-demo the `dp-mockup-streamer` is used (but this is only recommended for testing purposes, as the random data shows no VEP or P300 responses)

## Setup

1. Make a [conda](https://www.anaconda.com/download) environment with Python 3.12 as follows:

```
conda create --name dp-vep-demo python=3.12.15
```

2. Activate the `dp-vep-demo` conda environment as follows:

```
conda activate dp-vep-demo
```

3. Run the setup scripts to download all required modules. note: The setup script provided is meant for an ANT Neuro setup, however this demo will also work with other setups, provided that the lsl stream, selecteda channels and sampling frequency are given.

```
python setup_VEP_demo_antneuro.py
```

4. After downloading the modules using the setup script, install all the requirements of each of the downloaded Dareplane modules (control room, LSL recorder, speller, decoder, potentially mockup stream). Do so by changing the directory to the module root that contains the `requirements.txt` and do the following, still from within the active `dp-vep-demo` environment:

```
pip install -r requirements.txt
```

## Demo with an ANTneuro amplifier or Mockup streamer

This demo has been set up for the ANTneuro Eego amplifier together with one of the DCC lab's demo laptops. It uses 7 electrodes (Fz, Cz, Pz, POz, Oz, O1, O2) and a screen with a 60 Hz presentation rate and 1920 x 1080 resolution. The same setup script can be used for a demo with the Mockup-streamer

During the setup, use:

```
python setup_VEP_demo_antneuro.py
```


## Changing the demo
#TODO

## Running the demo

1. Activate the `dp-vep-demo` conda environment as follows:

```
conda activate dp-vep-demo
```

3. In the control room directory, find the file `run_VEP_demo'. In it is a Python command to start the control room. Run it from the control room root (or execute the .ps1 or .sh file directly):

```
python -m control_room.main --setup_cfg_path="path/to/dp-control-room/configs/cvep_speller.toml"
```

4. Open a browser and go to `localhost:8050`. You should see the control room. If you started the EEG source, you should see this at the left top.

5a. *Use this step for a demo with real eeg data*

    1. Start the stimulation method (VEP or ODDBALL) by pressing the corresponding `START` button, and check if the marker-stream lsl stream is there.
    
    2. Start the decoder by pressing `CONNECT_VISUALISATION` in the visualisation module.
    
    3. Once the decoder is initialized, there will be an 'output-average-stream' visible. To view the visualisation plot, go to `localhost:8088`, a blank plot should be visible, the browser can be dragged to a different monitor, to view the stimulation and output plot simultaneously
    
    4. In the stimulation window, press C to start (there is a 3 seconds delay after pressing start). To pause the stimulation press P, to reset the average press R, to quit press Q or ESC.
    
    5. In the plot tabblad, there is a sub-selection of channels possible, and there is a toggle to turn the standard deviation on (NOT implemented for the oddball paradigm).

5b. *Use this step for a demo with the mockup streamer*

    1. start the mockup-streamer by pressing `START_MOCKUP`
    
    2. Start the stimulation method (VEP or ODDBALL) by pressing the corresponding `START` button, and check if the marker-stream lsl stream is there.

    3. Start the decoder by pressing `CONNECT_VISUALISATION` in the visualisation module.
    
    4. Once the decoder is initialized, there will be an 'output-average-stream' visible. To view the visualisation plot, go to `localhost:8088`, a blank plot should be visible, the browser can be dragged to a different monitor, to view the stimulation and output plot simultaneously
    
    5. In the stimulation window, press C to start (there is a 3 seconds delay after pressing start). To pause the stimulation press P, to reset the average press R, to quit press Q or ESC.
    
    6. In the plot tabblad, there is a sub-selection of channels possible, and there is a toggle to turn the standard deviation on (NOT implemented for the oddball paradigm).


## Troubleshooting
- If you do not get the control room started, try the following: 
  - Kill all Python processes (e.g., hold ctrl+c, and/or `pkill -f python`), and restart.
  - Make sure there are no other LSL streams running yet (e.g., the EEG/mockup stream). Start the control room first. Only when the control room is alive, start any other streams.
