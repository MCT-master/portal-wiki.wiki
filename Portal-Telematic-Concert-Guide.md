# Introduction

This wiki page will describe the steps that were taken to perform a telematic concert from the MCT portal using the LOLA4 rack.

## Setup

### Using the LOLA4 rack

<figure style="float: none">
   <img src="https://drive.google.com/uc?&id=1RgrepoN2R8W1gtzQ9XsLGXi8SS2FtVEQ" alt="Whoops!" width="auto" />
</figure>

The LOLA4 rack was designed to be and all-in-one, portable solution for low latency telematic performance. The LOLA computer on the LOLA4 rack works the exact same way as the LOLA computer in the portal, and also features a mixer on top of the rack.

<figure style="float: none">
   <img src="https://drive.google.com/uc?&id=16GToLVGi0wDUn5jcQKzuwZE2X6I0MRTd" alt="Whoops!" width="auto" />
</figure>

You can control the LOLA4 computer using the wireless mouse and keyboard inside of the rack. If the mouse or keyboard isn’t working, first try switching it with the mouse or keyboard from the LOLA3 rack. If it still doesn’t work, make sure to replace the batteries on the mouse.

### Concert setup

<figure style="float: none">
   <img src="https://drive.google.com/uc?&id=17ieTgMZKO_cqILRP40zSpogeQIGSlVtZ" alt="Whoops!" width="auto" />
</figure>

As shown in the above flowchart, we have two sources of audio and video for this concert: audio and video from upstairs (the MCT portal) and audio and video from downstairs (Salen). Audio from upstairs is routed both to LOLA and to the LOLA4 rack, while video from upstairs is only routed to LOLA. From LOLA, we get the audio and the video from downstairs. The audio is routed to the LOLA4 mixer, while the video is routed to a monitor where the upstairs performers can see the downstairs performers and a monitor behind the upstairs performers for video capturing purposes. 

Once a connection is received from downstairs, you may mix the audio from downstairs using the LOLA4 rack mixer. After that, you may route the audio from the LOLA4 rack to the stagebox, which then sends it to the Midas M32 mixer, and finally sends it to the speakers so the performers can monitor their performance. 

### Possible Issues

The biggest issue to look out for in this project is jitter created by LOLA. We have found the longer the LOLA computer remains on, the more jitter is created, but this can be temporarily fixed by simply turning the computer off for a little while. 
