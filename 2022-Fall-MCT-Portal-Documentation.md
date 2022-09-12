# Audio Routing Setup

## General Setup

1. At the back right of the mixer, press the power switch.

<img src="https://www.uio.no/english/studies/programmes/mct-master/blog/assets/image/2022_09_12_jackeh_midas_on_finger.gif" width="400" height="444" />

2. On the mixer, turn down the far-right fader. This is the master fader controlling the volume output for the entire mixer. By turning it down you are ensuring that you do not accidentally create a feedback loop or otherwise damage the system when you switch the speakers on.

<img src="https://github.com/MCT-master/mct-master.github.io/blob/8709dd441a3642d406ac932a4d2175844d5f98e7/assets/image/2022_09_12_jackeh_2_master_fader_turn_down.jpg" width="400" height="300" />

3. Next, switch on the SD8 Stagebox at the front of the room. It’s on the floor below the four NEC TVs. All the input sources in the room (3 shotgun mics in the ceiling, 2 gooseneck mics on the tables and the stereo 3.5mm jack) are routed through this box and then passed to the Midas through a single network cable.

<img src="https://github.com/MCT-master/mct-master.github.io/blob/8709dd441a3642d406ac932a4d2175844d5f98e7/assets/image/2022_09_12_jackeh_3_stagebox.jpg" width="400" height="300" />

4. Switch on the two Genelec speakers hanging from the ceiling either side of the NEC TV’s, which are the main stereo output for the room. The power switches are on the back. Green LEDs will light up on the front side of the speakers.

5. The Midas mixer should have automatically loaded the correct preset (MCT-PORTAL-2022) on startup. The preset name will appear on the top line of the Midas screen. If you do not see the right preset name, you will need to load it manually.

To load the preset:
> Press the View button in the Show panel of the Midas. On the screen select Scenes and the scroll to MCT-PORTAL-2022. Press the dial to select the preset, and then press the right arrow to confirm your selection. The default MCT-PORTAL-2022 scene is now loaded.

<img src="https://github.com/MCT-master/mct-master.github.io/blob/8709dd441a3642d406ac932a4d2175844d5f98e7/assets/image/2022_09_12_jackeh_5_preset_check.jpg" width="400" height="300" />  

<br/><br/>

***

## For Zoom

1. Select inputs 17-32 with the buttons on the far-left of the Midas. Channels 23 & 24, labeled ‘FromZoom’, will be lit up red. Move one of these two faders up to 0dB if they are not already. These two channels are linked, so you can move one fader and the other will follow.

<img src="https://github.com/MCT-master/mct-master.github.io/blob/8709dd441a3642d406ac932a4d2175844d5f98e7/assets/image/2022_09_12_jackeh_6_from_Zoom.jpg" width="400" height="300" />

2. Press the Sel button above one of the From Zoom channels to select that channel, then you should see that the Main Stereo button on the Main Bus section is flashing. If it is not, press Main Stereo now. These channels are now sending directly to the main stereo output i.e., the Genelec speakers.

<img src="https://github.com/MCT-master/mct-master.github.io/blob/8709dd441a3642d406ac932a4d2175844d5f98e7/assets/image/2022_09_12_jackeh_7_FromZoom_main_stereo_check.jpg" width="400" height="300" />

3. Check that Buses 1-8 are selected by pressing the Bus 1-8 button. The first two buses will light up red and read ‘ToZoom’. Press Fader Flip and then select one of the two To Zoom buses using the corresponding Sel button. Go back to inputs 1-16 and the faders on inputs 1-7 should move up. This indicates that these inputs are being sent to Zoom. However, if the faders don’t move, you can adjust them up now while in fader flip mode with bus 1 or 2 selected. Buses 1 and 2 are linked, so any adjustments you make to one will be mirrored on the other.

<img src="https://github.com/MCT-master/mct-master.github.io/blob/8709dd441a3642d406ac932a4d2175844d5f98e7/assets/image/2022_09_12_jackeh_8_ToZoom_inputs_up_fader_flip.jpg" width="400" height="300" />

<br/><br/>

***

## For Lola

1. Switch on the SSL and RME by turning on the power strip in the studio rack.

<img src="https://github.com/MCT-master/mct-master.github.io/blob/8709dd441a3642d406ac932a4d2175844d5f98e7/assets/image/2022_09_12_jackeh_9_rme_ssl_power_strip.jpg" width="400" height="300" />

2. On inputs 1-16, channels 9-16 are coming from the RME, which in turn receives audio from the Lola PC. If you are connected to the Videoroom or another Lola PC through Lola, you should see levels on these channels.

<img src="https://github.com/MCT-master/mct-master.github.io/blob/8709dd441a3642d406ac932a4d2175844d5f98e7/assets/image/2022_09_12_jackeh_10_from_RME.jpg" width="400" height="300" />

3. Select buses 9-16 and ensure that all the faders are turned up. These buses are the sound going out to the RME, which in turn sends to the Lola PC. Select Bus 11 (the third channel in the bus section), press Fader Flip and then turn up and unmute channels 1-7. These channels are now going out to the RME and in turn to Lola.

<img src="https://github.com/MCT-master/mct-master.github.io/blob/8709dd441a3642d406ac932a4d2175844d5f98e7/assets/image/2022_09_12_jackeh_11_to_RME.jpg" width="400" height="300" />

<br/><br/>

***

# Audio Routing Flowchart

![Flow Chart Audio Routing Portal](https://user-images.githubusercontent.com/91690966/189712335-8ab0130a-650e-4380-b2b0-7060468fce15.jpg)

NOTE: This flowchart only contains the physical audio routing of the room. 