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

# Video Routing Setup

## Portal Video Equipment

### Display:
- NEC 4x TV
- Sony 
- Projector
- 2 monitors

### Cameras:
- PTZ
- Logitech 1, 2 
- Huddly

### PCs:
- Zoom 1
- Zoom 2
- LOLA

## Signal Chain in the Portal Room
<br></br>
<img src="https://user-images.githubusercontent.com/55641051/189752542-47e2698d-502e-4df8-8d06-eb09e0b8b596.jpeg" width="850" />

## How to Use & Practice Video Routing

### 1. Turning on Monitors and the Projector

Before setting up a video meeting, monitors and routing devices should be turned on. Turn on the monitors you would like to use by following the instructions below.

**Turn on the NEC TV by using the remote.**

<img src="https://user-images.githubusercontent.com/111743166/189731480-d8c95a56-d640-4b6d-9650-a453939d7865.png" width="500" />

**Turn on the Samsung TV by using the remote.**

<img src="https://user-images.githubusercontent.com/111743166/189737567-2a00975b-c256-46f5-bc1f-95b07ad5faaf.png" width="500" />

**Turn on the projector by using the remote.**

<img src="https://user-images.githubusercontent.com/111743166/189737704-7ecc20b8-b02b-45e2-a6ff-74fa3354063f.png" width="500" />

**Turn on the two monitors behind the mixer using the remotes.**

<img src="https://user-images.githubusercontent.com/111743166/189737875-b9beccba-5e36-4b43-b95b-636900624454.png" width="500" />

## 2. Turning on the Computers

In the portal room, different computers are dedicated to different communication solutions. Below are the three computers that can be used to set up a video meeting. Make sure they are booted and logged in, depending on your communication solution. Please check the DIAGRAM OF THE PORTAL ROOM to see how the monitors are connected to the computers.

• **Zoom PC 1** (You will find its keyboard and mouse on the desk)

<img src="https://user-images.githubusercontent.com/55641051/189756540-a498e186-3c4c-4bef-8783-7076f9d70397.jpg" width="500" />

• **Zoom PC 2**

<img src="https://user-images.githubusercontent.com/111743166/189738365-e6ad4342-2f06-4d7c-bcc1-216ae3663915.png" width="500" />

• **LoLa PC**

<img src="https://user-images.githubusercontent.com/111743166/189738450-d9c320be-cb16-49c1-bdc6-765f38bc676b.png" width="500" />

## 3. Routing the Video Using HDMI Matrix

**Turn on the HDMI Matrix using the remote.**

<img src="https://user-images.githubusercontent.com/111743166/189738605-6cb30fe2-88e9-4789-88d0-e8a04aa33cda.png" width="500" />

Route the input signals from computers to either of the monitors by pressing the corresponding numbers consecutively. The corresponding LED will illuminate green. You can use the remote or the buttons on the device.

<img src="https://user-images.githubusercontent.com/111743166/189738824-8bfcc1c8-9c1c-4bfb-a39c-ba36312f5d5e.png" width="500" />

**Examples:**

Routing Lola PC to NEC TV:

> INPUTS 4 + OUTPUTS 1
<br></br>
<img src="https://user-images.githubusercontent.com/55641051/189760856-cfd09292-e0f9-4a20-a202-1350599c24ae.gif" width="400" />

Routing Zoom PC 1st screen to NEC TV, Zoom PC 2nd screen to Sony TV:

> INPUTS 1 + OUTPUTS 1 + INPUTS 2 + OUTPUTS 2
<br></br>
<img src="https://user-images.githubusercontent.com/55641051/189760967-60bc2bb7-0b1e-41e7-8101-6d0defe62c22.gif" width="400" />

Routing Zoom PC 1st screen to both NEC TV and Sony TV, Zoom PC 2nd screen to the projector:

> INPUTS 1 + OUTPUTS 1 + OUTPUTS 2 + INPUTS 2 + OUTPUTS 3
<br></br>
<img src="https://user-images.githubusercontent.com/55641051/189760926-a15d3556-165c-49e0-8efe-0c8b55f0c367.gif" width="400" />

## 4. Using the Cameras


In the portal room, four cameras can be used in video communication. Please check the [DIAGRAM OF THE PORTAL ROOM] to see how the cameras are connected to the system.

As seen on the [DIAGRAM], the Logitech camera-1 and the webcam are connected to the Logitech Group. This device turns on automatically when the computer starts. Ensure the cables are connected as shown in the [DIAGRAM].

**• PTZ Camera**

Ensure that the power switch on the backside is on.
![IMG_0229](https://user-images.githubusercontent.com/55641051/189761826-835ac554-0166-472a-b9d1-4769200f558c.JPG)

<img src="https://user-images.githubusercontent.com/111743166/189739442-5746b494-0fb3-4ff5-b0c5-a9a3b80645a9.png" width="500" />

Then, turn on using the remote. This camera can move over three axes. Change the lens angle using the remote.

<img src="https://user-images.githubusercontent.com/111743166/189739442-5746b494-0fb3-4ff5-b0c5-a9a3b80645a9.png" width="500" />

**• Logitech ZM 1**

It automatically wakes up when you join a meeting. Use the remote to zoom in and out, mirror, and change the lens angle.

<img src="https://user-images.githubusercontent.com/111743166/189739892-86776a44-c51a-4354-bdd2-d95468c82608.png" width="500" />

**• Logitech Zoom Camera (Back)**

It automatically wakes up when you join a meeting. Use the remote to zoom in and out, mirror, and change the lens angle.

<img src="https://user-images.githubusercontent.com/111743166/189740008-45da41aa-0ad3-430b-a1f6-7e776fbb5b61.png" width="500" />