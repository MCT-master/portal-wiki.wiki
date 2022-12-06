This guide provides a detailed documentation of the audiovisual setup in the Portal. It is split into two sections: audio and video.

# Audio Routing Setup

This section explains the audio routing within the Portal. The standard Portal scene 'MCT—Portal-2022' on the Midas M32 mixer is the reference for this wiki. This scene should load by default on startup, and provides a routing that works for most standard applications of the Portal, including Zoom and LOLA. Please note that alternative routing is required to use the spatial audio system.

A full audio routing diagram can be found below.

## Audio Equipment in the Portal

* **Mixers & boxes**
    * Midas M32 mixer - 32 input channels, 16 output channels
    * 2 Behringer SD8 Stageboxes
        * 1 for microphone/line inputs, connected to room mics and minijack by default.
        * 1 for spatial array output, requires dedicated audio scene within the Midas mixer

* **Computers**
    * Zoom PC for connecting to Zoom
    * LOLA PC for using LOLA software for network musical performances

* **Microphones & Input Cables**
    * 1 minijack cable
    * 3 ceiling mounted shotgun microphones
    * 2 tabletop gooseneck microphones

* **Speakers & Outputs**
    * Stereo pair of ceiling mounted Genelec speakers
    * 8 speakers of spatial audio array
    * RME audio interface and SSL connected to the LOLA PC

* **Other**
    * Logitech Group video conferencing system (connected to Zoom PC) for backup (see Troubleshooting)

## Starting Up Audio in the Portal

### Start-Up Order

Start up the audio components of the Portal in the following order:

1. Turn on the Midas mixer using the power switch located on the back. Turn down the master fader on the far right of the main board. The default Midas scene called 'MCT-PORTAL-2022' should be loaded. If it is not:
    * Press the View button in the Show panel of the Midas. On the screen select Scenes and the scroll to MCT-PORTAL-2022. Press the dial to select the preset, and then press the right arrow to confirm your selection. The default MCT-PORTAL-2022 scene is now loaded.

<img src="https://www.uio.no/english/studies/programmes/mct-master/blog/assets/image/2022_09_12_jackeh_midas_on_finger.gif" width="270" height="300" />
<img src="https://github.com/MCT-master/mct-master.github.io/blob/8709dd441a3642d406ac932a4d2175844d5f98e7/assets/image/2022_09_12_jackeh_2_master_fader_turn_down.jpg" width="400" height="300" />

2. Turn on the Stagebox SD8 located at the back of the room using the switch on the right-hand side.

<img src="https://github.com/MCT-master/mct-master.github.io/blob/8709dd441a3642d406ac932a4d2175844d5f98e7/assets/image/2022_09_12_jackeh_3_stagebox.jpg" width="400" height="300" />

3. Turn on the main stereo Genelec speakers using the switches located on the back. Green LEDs will show on the fronts when the speakers are on. **It is important this step is done last to avoid any pops and clicks when switching on the Midas. Failing to do so can result in damage to the speakers.**

## Mixer Inputs and Outputs

### Inputs

* **Inputs 1-8** receive from the Stagebox SD8 located at the front of the room, and contain the most frequently used cables and microphones in the room.
    * **Inputs 1-2:** Stereo pair for the minijack cable. Connect your headphone out on your laptop during Zoom sessions to play audio. 
    * **Inputs 3-5:** Ceiling mounted shotgun microphones. These microphones require phantom power.
    * **Inputs 6-7:** Tabletop gooseneck microphones. These microphones require phantom power.
    * **Input 8:** Not used

* **Inputs 9-16** receive from the LOLA PC via the RME. These inputs allow us to receive up to 8 channels of low-latency audio through the LOLA network.

* **Inputs 17-24** contain only the audio received from the LOLA PC.
    * **Inputs 17-22:** Not used
    * **Inputs 23-24:** Stereo pair from the LOLA PC.

* **Inputs 25-32** are not used in the default Midas scene.

### Outputs

* **Outputs 1-8** are sent to the LOLA PC via the RME. These inputs allow us to send up to 8 channels of low-latency audio through the LOLA network. In the default Midas scene buses 1-8 are routed to outputs 1-8.

* **Outputs 9-10** are sent out to the Zoom PC. In the default Midas scene buses 9-10 are routed to outputs 9-10.

* **Outputs 11-14** are not used in the default Midas scene.

* **Outputs 15-16** are the main stereo Genelec speakers mounted at the back of the room. You can route input channels to these speakers by selecting the channels using the 'SEL' buttons and then pressing Main Stereo.

## Physical Audio Routing Diagram

Below is the physical audio routing within the Portal. Please note this is does not include the routing within the Midas mixer i.e., which physical inputs go to which input channels and buses go to which physical outputs etc. This routing is part of the Midas scene, and therefore for most common use cases such as Zoom and LOLA, you do not need to change these settings. The Logitech systm is also not included (connected to the Zoom PC via mini jack).

![Flow Chart Audio Routing Portal](https://user-images.githubusercontent.com/91690966/189712335-8ab0130a-650e-4380-b2b0-7060468fce15.jpg)

## Setting Up Zoom and LOLA

### Zoom Audio Routing

The Zoom PC is connected into the Portal's audio system. On the Midas there are two dedicated channels each for both sending to and receiving from Zoom.

<img src="https://github.com/MCT-master/mct-master.github.io/blob/8709dd441a3642d406ac932a4d2175844d5f98e7/assets/image/2022_09_12_jackeh_6_from_Zoom.jpg" width="400" height="300" />
<img src="https://github.com/MCT-master/mct-master.github.io/blob/8709dd441a3642d406ac932a4d2175844d5f98e7/assets/image/2022_09_12_jackeh_8_ToZoom_inputs_up_fader_flip.jpg" width="400" height="300" />

* **Input channels 23-24 receive from Zoom.** On the default Midas scene these will be lit red and labeled 'FromZoom'. Send these channels to the main speakers by selecting either channel using the 'SEL' button and pressing Main Stereo in the Main Bus section. Inputs 23-24 are linked by default, therefore any action you perform on one will be mirrored on the other.

* **Buses 1-2 are sent to Zoom.** On the default Midas scene these will be lit red and labeled 'ToZoom'. Press the Fader Flip button and select one of these channels. You can adjust the sliders in the inputs to send channels to Zoom. In most scenarios you will want to send Channels 1-7 (the room microphones and minijack) to Zoom. Buses 1-2 are linked by default, therefore any action you perform on one will be mirrored on the other.

### LOLA Audio Routing

The LOLA PC is connected to the Portal's audio system. There are 8 dedicated send channels and 8 dedicated receive channels for the LOLA PC.

<img src="https://github.com/MCT-master/mct-master.github.io/blob/8709dd441a3642d406ac932a4d2175844d5f98e7/assets/image/2022_09_12_jackeh_10_from_RME.jpg" width="400" height="300" />
<img src="https://github.com/MCT-master/mct-master.github.io/blob/8709dd441a3642d406ac932a4d2175844d5f98e7/assets/image/2022_09_12_jackeh_11_to_RME.jpg" width="400" height="300" />

* Inputs 9-16 are received from the LOLA PC. On the default Midas scene these will be lit turquoise and labeled 'FromRME'. You can route these inputs as you would any other received channels. Unlike Zoom, each input is independent, therefore you must set the levels/routing of each separately.

* Outputs 1-8 (via buses 1-8) are sent to the LOLA PC. On the default Midas scene these will be lit turquoise and labelled 'ToRME'. You can route any received audio to these outputs. Unlike Zoom, each output is independent, therefore you must set the levels/routing of each separately.

**Note:** in order to use the LOLA PC with the Midas, you must also turn on the RME audio interface and the SSL, both of which are located in the rack to the right of the Midas. To switch them on, press the switch on the extension cord located in the bottom of the rack.

<img src="https://github.com/MCT-master/mct-master.github.io/blob/8709dd441a3642d406ac932a4d2175844d5f98e7/assets/image/2022_09_12_jackeh_9_rme_ssl_power_strip.jpg" width="400" height="300" />

## Troubleshooting

* **I do not see any levels on the Midas from the microphones**
    * Ensure the Stagebox at the back of the room is switched on. This is required for the micrphones to be received at the Midas.
    * Make sure +48V phantom power is on the shotgun and tabletop microphones. You can check this by selecting each mic with its corresponding 'SEL' button and pressing the +48V button in the top left section of the top panel, labelled CONFIG/PREAMP.

* **I see levels in the mixer but I don't hear anything in the room.**
    * Ensure the main stereo Genelec speakers are switched on.
    * Make sure the required inputs (either from the Stagebox on channels 1-7, the RME on channels 9-16 or channels 23-24 from Zoom) are being sent to the main speakers. Select the relevant channel(s) using the 'SEL' buttons and press main stereo in the top panel.

* **I hear feedback on the main speakers or on my laptop speakers.**
    * Make sure you mute your laptop speakers and microphone in the Zoom room to avoid feedback loops.

* **The MIDAS malfunctions in another way.**
    * The default MIDAS preset (scene) for Zoom is called  “MCT-PORTAL-2022”. Reload this scene by clicking the View button on the right of the console, scroll over to scenes, select the scene and hit load. You can check the wiki page for the MIDAS32 for more detailed information [here](https://github.com/MCT-master/portal-wiki/wiki/2021-Fall-Midas-M32-documentation).
    * You can use the Logitech system for backup if the MIDAS fails to deliver completely. It is a remote system that has a speaker and two microphones directly connected to the Zoom PC. You can find it right under the NEC TV's. In the Zoom Room settings, change the speaker and microphone device to 'Logi Group Speakerphone' and enter the room passcode in order to use it. Do not forget to change it back after you used it to make life easier for troubleshooting the next time. 



# Video Routing Setup

This section demonstrates the video connections, related information and some troubleshooting in Portal.

## Video Equipment in Portal Room

### Display
- NEC 4x TV
- Sony 
- Projector
- 2 monitors

### Cameras
- PTZ
- Logitech 1, 2 
- Huddly

### PCs
- Zoom 1
- Zoom 2
- LOLA

## <a name="head01"></a>Video Routing Flowchart
<br></br>
<img src="https://user-images.githubusercontent.com/55641051/189752542-47e2698d-502e-4df8-8d06-eb09e0b8b596.jpeg" width="850" />

## How to Use & Practice Video Routing

### 1. Turning on Monitors and the Projector

Before setting up a video meeting, monitors and routing devices should be turned on. Turn on the monitors you would like to use by following the instructions below.

**Turn on the NEC TV by using the remote.**

<img src="https://user-images.githubusercontent.com/111743166/189731480-d8c95a56-d640-4b6d-9650-a453939d7865.png" width="500" />

**Turn on the Samsung TV by using the remote.**

<img src="https://user-images.githubusercontent.com/111743166/189737567-2a00975b-c256-46f5-bc1f-95b07ad5faaf.png" width="500" />

**Turn on the projector using the main "Ceiling Speakers and Projector" switch, then by remote if necessary.**

<img src="https://user-images.githubusercontent.com/111743166/189737704-7ecc20b8-b02b-45e2-a6ff-74fa3354063f.png" width="500" />
<img src="https://user-images.githubusercontent.com/55641051/205776551-ed790906-d7ca-4055-927d-e0d021fa9820.jpg" width="500" />


**Turn on the two monitors behind the mixer using the remotes.**

<img src="https://user-images.githubusercontent.com/111743166/189737875-b9beccba-5e36-4b43-b95b-636900624454.png" width="500" />

### 2. Turning on the Computers

In the portal room, different computers are dedicated to different communication solutions. Below are the three computers that can be used to set up a video meeting. Make sure they are booted and logged in, depending on your communication solution. Please check the [video routing flowchart](#head01) to see how the monitors are connected to the computers.

• **Zoom PC 1** (You will find its keyboard and mouse on the desk)

<img src="https://user-images.githubusercontent.com/55641051/189756540-a498e186-3c4c-4bef-8783-7076f9d70397.jpg" width="500" />

• **Zoom PC 2**

<img src="https://user-images.githubusercontent.com/111743166/189738365-e6ad4342-2f06-4d7c-bcc1-216ae3663915.png" width="500" />

• **LoLa PC**

<img src="https://user-images.githubusercontent.com/111743166/189738450-d9c320be-cb16-49c1-bdc6-765f38bc676b.png" width="500" />

### 3. Routing the Video Using HDMI Matrix

**Turn on the HDMI Matrix using the remote.**

<img src="https://user-images.githubusercontent.com/111743166/189738605-6cb30fe2-88e9-4789-88d0-e8a04aa33cda.png" width="500" />

Route the input signals from computers to either of the monitors by pressing the corresponding numbers consecutively. The corresponding LED will illuminate green. You can also use the remote instead of the buttons.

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

### 4. Using the Cameras

In the portal room, four cameras can be used in video communication. Please check the [DIAGRAM OF THE PORTAL ROOM] to see how the cameras are connected to the system.

As seen on the [video routing flowchart](#head01), the Logitech camera-1 and the webcam are connected to the Logitech Group. This device turns on automatically when the computer starts. Ensure the cables are connected as shown in the [video routing flowchart](#head01).

**PTZ Camera**

Ensure that the power switch on the backside is on.

<img src="https://user-images.githubusercontent.com/55641051/189761826-835ac554-0166-472a-b9d1-4769200f558c.JPG" width="500" />

Then, turn on using the remote. This camera can move over three axes. Change the lens angle using the remote.

<img src="https://user-images.githubusercontent.com/111743166/189739442-5746b494-0fb3-4ff5-b0c5-a9a3b80645a9.png" width="500" />

**Logitech ZM 1**

It automatically wakes up when you join a meeting. Use the remote to zoom in and out, mirror, and change the lens angle.

<img src="https://user-images.githubusercontent.com/111743166/189739892-86776a44-c51a-4354-bdd2-d95468c82608.png" width="500" />

**Logitech Zoom Camera (Back)**

It automatically wakes up when you join a meeting. Use the remote to zoom in and out, mirror, and change the lens angle.

<img src="https://user-images.githubusercontent.com/111743166/189740008-45da41aa-0ad3-430b-a1f6-7e776fbb5b61.png" width="500" />

**Using Other Cameras**

If you want to add other cameras to the system, they need to either be connected to the computer or go through Logitech's system. Then' you can select your camera on the iPad. Make sure that necessary drivers are installed for that camera.

### 5. Starting A Meeting

You can use the iPad on the desk to start meetings. It has an interface that allows you to control several things of a meeting.

<img src="https://user-images.githubusercontent.com/55641051/205773296-e1d4dea0-b2e2-45a6-b444-21ab122a6574.jpg" width="500" />


## Troubleshooting

In such a complex environment, it's ok if things doesn't work in your first try. Here are some troubleshooting steps on most probable scenarios.

- __If the screens are not extended (but duplicated):__ Make sure that you did the video routing on the HDMI mixer correctly. Restarting may help at this pooint.
- __If there is no internet connection on the iPad:__ The iPad is connected to the internet through an ethernet cable. Make sure that this ethernet cableis connected.
- __If PTZ Camera doesn't start:__ Make sure that it's turned on using the remote, and it's switched using the button behind backside.
- __If projector doesn't start:__ Make sure that the main "Projector and SPeaker Array" switch is on.