# Midas M32 documentation - A guide for the MCT-students
### Current Firmware: 4.06
Jakob Høydal, Arvid Falch, Kristian Wentzel, Joseph Clemente

# Introduction
The Midas M32 is one of the most popular entry-level digital audio mixers. It can do a broad spectrum of functions. Some are useful and others are less functional for the MCT-student’s daily use. In this guide, the most basic functions for understanding a digital mixer-workflow are covered, so you will be prepared to understand how to work with the mixer.  Some in-depth functions will also be covered, to make your workflow easier, or to learn more about what you can do with the mixer. 

# Table of Contents
### 1. Basic mixer operations
    1.1 Layers
    1.2 Select-button
    1.3 Linking channels
    1.4 Show Control
    1.5 Channel assignments and naming
    1.6 Channel processing 
        1.6.1 Config/preamp
        1.6.2 Gate
        1.6.3 Dynamics
        1.6.4 Equalizer
        1.6.5 Bus Send
        1.6.6 Main Bus
    1.7 DCA Groups and busses
        1.7.1 Buses
        1.7.2 DCA Groups
        1.7.3 Groups 
### 2. FX uses 
    2.1 Inserts
    2.2 Delay/Reverb/etc.
### 3. Aux/Send/Receive 
    3.1 FX processing 
    3.2 Aux assignments
    3.3 Headphone output/mix
### 4. Routing 
### 5. Connection and controlling the mixer from outside sources
    5.1 Remote Control
    5.2 DAW Control
### 6. Special features/ Cool things to know
    6.1 Talkback
    6.2 Function buttons
### 7. Conclusion / Troubleshooting 

# 1. Basic mixer operations

A digital mixer is quite different from an analog mixer, but still it’s also similar to how an analog mixer is constructed. This part of the guide covers how to operate a digital mixer, and how the basic functions of a digital mixer works. 

## 1.1 Layers
You can access different layers on this mixer for both the inputs and the buses. These layer buttons are located to the left of the input channels for input layers and to the left of the bus channels for the bus layers. Once a layer is selected, the mixer will display the levels of that specific layer as previously saved. You can view the input layers below.

As you can see, the four different layers are inputs 1-16, inputs 17-32, AUX in USB, and the bus master. You can view the bus layers below.

For our purposes, the most important layers here are bus 1-8, bus 9-16, and group dca 1-8.


## 1.2 Select button
While working on each different channel of the mixer, be sure that the “SEL” button on the top is lit up. This is the select button, and it allows you to make adjustments to the channel that is selected, as well as the channel that it is linked to. 


Once the select button is activated, every control on the upper portion of the mixer to the left of the screen will affect the selected channel. This includes config/preamp, gate, dynamics, equalizer, bus sends, recorder, and the main bus.

## 1.3 Linking channels

Linking channels will link a currently selected even-numbered channel with the channel one higher than it. When this happens, both channels will share the exact same functionality and settings, including volume and everything on the upper left side of the mixer. To link channels, start on the “Home” screen and find the “Link” command on the bottom left.


Once you press the button, you will receive a warning (shown below), and after you confirm, both channels will be linked. You can follow the same process to unlink the channels as well.


## 1.4 Show Control
Maybe the most useful function in a digital mixer is the ability to recall and store shows. This means that all your settings, faders and so on will be saved so it can be recalled. On the M32, this is quite easy since it has its own dedicated buttons for it. Under the Talkback function on the right side of the mixer, we have Show Control. If you hit View, a screen will show. Here you can load and save scenes from the mixers local memory, or from a USB drive. The USB comes in handy when you want to take a show to a different mixer. Remember: Do not overwrite shows that are custom for the mixer. There are plenty of available slots to save your file. 


////FIGURE 1.4\\\\




## 1.5 Channel assignments and naming

Once you decide what a channel will be used for, you may name the channel, give it a corresponding icon, and color code it for convenience and ease of use. To start you must go to the “Setup” menu.

On the left side, you can easily change the color and symbol, as well as changing the channel you’re editing as you go. On the right, you can change the name of the channel. Once you press the rightmost knob, a keyboard will appear that will allow you to type the new name.




## 1.6 Channel Processing

To access channel processing, be sure to push SEL on the channel you wish to process. 
The channel processing is accessed on the top left on the mixer. Also remember that to activate the channel processing you will have to press the corresponding button, for example EQ for equalizer or GATE for the gate. You can dial in any changes on the channel processing panels, but unless the main button of each panel is selected the changes will not affect the signal. When the button is lit you will be able to audition the processing. This is great for A/B listening. You can also view your processing on the screen, press VIEW on the panel you’re working on to see what you are doing visually. 




### 1.6.1 Config/Preamp: 
On this panel you can control the input gain, add phantom power (48v) and polarity flip the signal if there are phase issues. There’s also a hipass filter (LOW CUT) which is not part of the designated EQ setup. 


 
### 1.6.2 Gate: 
A traditional gate with expander and ducking functions. Press VIEW for more functionalities in the display. 

### 1.6.3 Dynamics:
A compressor/limiter. From this panel you can control the threshold. Press VIEW to get more control and functions in the display. 

The GATE and DYNAMICS also share a meter displaying the threshold for the gate and gain reduction for the compressor.





### 1.6.4 Equalizer: 
4 band EQ. Separated into Low, Lo Mid, Hi Mid and High. 
Width sets the Q factor, then dial in the frequency and add or decrease gain. The different modes are set with the MODE button and resemble traditional Low pass, High pass and Band Pass filters. 




### 1.6.5 Bus Sends
Here you can send your selected channel to any bus the old fashioned way. Because the buses are stereo tracks, button 1/3 controls how much you send to the stereo bus and button 2/4 controls panning. Look further down in the Buses section to learn how to do it the easy way. 






### 1.6.6 Main Bus
This panel is for sending to the stereo mix. When an input channel is selected you have to press MAIN STEREO on this panel to send the audio to the main stereo out. This should be the first step in troubleshooting when you're unable to hear a signal. 






PORTAL TIP: To avoid feedback in the portal, we do not send the microphones to the main stereo output, just to the zoom bus. 


## 1.7 DCA Groups and buses


### 1.7.1 Buses
Buses are output tracks that are sent out of the mixer. We can select which and how much of the input channels we want to send to a bus. In the portal we use buses to send audio to zoom or Lola (the RME). There are 16 buses on the Midas, but as we usually send stereo tracks out of the mixer it is more convenient to think of them as 8 stereo buses. 
Push SEL to select your bus (select bus 1 and bus 2 will be automatically selected as well), then push FADER FLIP.  Now you can determine how much you want to send from each input channel just by moving their faders. 
Also, if you ever wonder what is being sent to a bus, just push SEL (the bus you want to inspect), > FADER FLIP, and the faders will automatically display the level at which they are sent to the bus. Buses are sent as they are, i.e. you cannot apply any signal processing to the buses. Buses are great for dedicated monitor mixes.

### 1.7.2 DCA Groups
DCA groups are a simple way to control the volume of any group of tracks. The fader of a DCA group is only a control signal, so there are no stereo tracks in the DCA. Use one DCA for each group you need to control. To access and choose which input channels to control with a DCA group, press and hold (important) SEL and then press SEL on the input channels you wish to control with the DCA fader. You can choose as many as you want. This enables you to set a balanced mix on the input channels but still be able to reduce or increase the volume on the group as a whole without losing the balance between the tracks. DCA groups can also contain FX tracks. There are 8 DCA groups on the MIDAS, 






# 5 Connecting and controlling the mixer from outside sources

## 5.1 Remote Control
Besides using the faders and buttons on the mixer, the M32 can also be controlled by using a computer or tablet. This makes the mixer available on any computer or tablet on the same network, so you can change almost all parameters without being physically beside the mixer. BUT this applies only to parameters you are using while mixing. This means that you can't change settings or configurations remotely. 

For doing remote control, you need to connect the device to the mixer. This can be a wifi router or a switch. You plug the router, switch or wifi access point through the “Ethernet” RJ45-plug on the back side of the mixer. The other end of the cat5/6/7 cable should be plugged in one of the LAN ports, not WAN on your router. 
On the M32 go to Setup and go to the Network tab. From here you can assign IP-adress, Subnet Mask and Gateway manually or automatically. This depends on how you want to configure it, but if you are using a stand-alone router/access point, the easiest is to let the M32 decide what parameters it wants to use itself. This is done easily by pushing the DHCP button on the bottom left.
On your tablet or computer, open the M32 program, available on the Midas website or in the App Store. For computers the program is called M32 Edit, and in the App Store the app is called M32 Mix. 
In the M32 Edit or M32 Mix application, you connect to the same network as the mixer is connected to, launch the application/program and type in the same IP-address as the M32 defined in the “Network” tab. 

Now you have complete control over all the basic mix-functions and routing functions. 

////FIGURE 5.1\\\\



## 5.2 DAW Control

Sending and receiving audio from a Digital Audio Workstation (DAW) is fairly easy on the M32. You can both record 32 channels from the M32 and use it as a sound interface, or you can send 32 channels to the M32 to use something called “Virtual Soundcheck”. Virtual Soundcheck (VS) can be used to pre-produce and pre-mix audio stems, that you will later mix live. It’s also handy when you want to get to know the mixer, and experiment on it. VS lets you play around and get the mix you want, without using sources that's linear/live. 
To set up a virtual soundcheck, you first have to connect your computer to the M32. This can be done easily through the usb-card on the back of the M32. You also have to configure the routing in the mixer. To do this, you go to Routing, select Input from the tabs, and select the channels you want to have input from the card. 

Then you have to be in DAW Control. This is done by going to Setup, selecting Remote in the tabs, and enable “REMOTE BUTTON” in the bottom left. 
You can also change between playback or recording. This can be changed in the bottom left, where it says Record and Play. This enables either virtual soundcheck or record mode from the DAW/computer. 

////FIGURE 5.2\\\\



# 6 Extra features

## 6.1 Talkback

There are multiple ways of doing talkback to the sources in the mixer. But the easiest way is to use the in-built talkback. Here you have multiple functions built in already, so you can configure the talkback to whatever bus or output you want. 
The in-built talkback function is located on the top right side of the mixer. Here we have two channels, Talk A and Talk B. We also have a XLR microphone input, a level control, and a view button. The view button shows a page on the monitor, so you can control where and how the talkback sends. 

At the monitor, you can see we can assign the talkbacks to different locations. Since we have two channels, we can assign Talk A differently to Talk B. This is done in the tabs at Talkback A and B. Talkback destinations assign where you send it. Latching means that you only tap the Talk A or B once to latch it. If this isn’t enabled, you tap-to-talk Talk A or B to talk. 

////FIGURE 6.1.1\\\\
////FIGURE 6.1.2\\\\




## 6.2 Function buttons / Assign

To the right of the mixer, you have function buttons. On the mixer, they are called Assign. You can configure these buttons to control different parameters in the mixer. This includes effects, sends, MIDI, remote, mute and more. This is handy when you want to change parameters easily without going into menus and configurations. You also have three layers of function buttons. This is Layer A, B and C. Each layer can contain its own functions. 

To configure these buttons, you hit the view button on the bottom right of the Assign area. The monitor will now show the configure window for all of the function-buttons. As you can see in the image below, you can set all of the buttons to do it’s own thing over three layers. To change function buttons in a different layer, select the tab Set A, B and C. 

/////FIGURE 6.2\\\\

# 7. Conclusion and troubleshooting 

After reading this guide, we hope you will know how to operate the most basic functions, and some more advanced functions. Of course this guide does not cover all of the features the Midas M32 has, and you will stumble upon challenges. The best way to learn how the mixer works is to use it. Ask other students, and you can together discover how to solve a challenge. 



