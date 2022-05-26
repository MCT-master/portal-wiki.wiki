## **Telematic Interactive Systems**

The set up for the second part of the concert mainly focus on generating and processing audio data in real-time while interacting with two types of program in two different locations.

**Motion Controlled Interactive System**

[Blogpost](https://mct-master.github.io/motion-tracking/2022/05/20/hughav-mo-cap-reconfigurations.html) 

**Gestural Interactions for Multi-parameter Audio Control**

To recognize hand gestures, we use the Python library [Mediapipe](https://pypi.org/project/mediapipe/), a simple way to build world-class ML solutions and applications. [MediaPipe Hands](https://google.github.io/mediapipe/solutions/hands) is a high-fidelity hand and finger tracking solution. It employs machine learning (ML) to infer 21 3D landmarks of a hand from just a single frame. That way, the user can use the index finger to trigger audio effects. Moreover, using [Open Sound Control](https://pypi.org/project/python-osc/) server and client implementations in Python, this makes it possible to send UDP packets from Python to Pure Data, to finally output audio from the soundcard of the computer. The hand gestures are thus used as controllers for the multi-parameter audio effects (pitch, reverb, delay and modulation) in Pure Data.

<p align="center">
<img style="border:solid 5px #fff; margin: 0px 50% 0px;" src="https://raw.githubusercontent.com/MCT-master/mct-master.github.io/master/assets/image/2022_05_21_joachipo_webcam.png" alt="Webcam Tool"/><br>
</p>

<p align=center>Code and instructions for setting up the program can be found <a href="https://github.com/joachimpoutaraud/real-time-hand-gesture-recognition-for-audio-processing">here</a></center></p>

## **Video routing for audience**
The [Motion Controlled Interactive System](https://mct-master.github.io/motion-tracking/2022/05/20/hughav-mo-cap-reconfigurations.html) had a graphical interface to display what was going on. This system was located in the portal at Zeb, but the audience was located at Vilhelm Bjerknes hus at the library. 
We wanted to display the graphical output of the interactive system at ZEB for the audience at the library. This meant that we had to show both the live camera-feed and a screen-share at the same time. The problem with this is that the [NMP-kits](https://github.com/MCT-master/NMP-Portable-Kits 
) which displays the camera-feed cant run any other program than LOLA, meaning we had to display two video signals at one screen at the same time.

<p align="center">
<img style="border:solid 5px #fff; margin: 0px 50% 0px;" src="https://raw.githubusercontent.com/MCT-master/mct-master.github.io/master/assets/image/2022_05_26_jakobhoydal_video-routing.png" alt="Video routing"/><br>
</p>

Using the screen-share function of Zoom, the interactive music system shared their screen over the internet. This could be mixed together with the HDMI-signal from the NMP-kit going to the projector, using the [Blackmagic ATEM mini’s](https://www.blackmagicdesign.com/products/atemmini) picture-in-picture function. This was the best solution that we were able to do for this concert. This made the camera-feed from ZEB still able to have a low latency for the audience, but the screen-share from the Zoom-feed did not offer low latency and high framerate, resulting in a sporadic feed for the audience. This worked well enough for what we wanted to do, but a better solution should be made which is more stable. 


## **Promotion and Social Media**

### **Contact information for the Social Media representatives**
If you ever need to get a hold of the people in charge of the IMV’s or the Science Library’s social media accounts, here’s their info:
* Linn Katrine Hirsti (Science Library, Facebook & Instagram): [l.k.hirsti@ub.uio.no](mailto:l.k.hirsti@ub.uio.no)
* Julie Øderud Danielsen (IMV, Facebook): [j.o.danielsen@imv.uio.no](mailto:j.o.danielsen@imv.uio.no)

### **Posting Instagram Stories**
In order to post a promotional Instagram story, it’s important to take the following factors into account:
- Whether you post a photo or a video, it has to be clear what the content is depicting. Make sure that the visual content is not blurry and that people can understand what is going on without a lengthy explanation.
- Add relevant information without crowding the screen with text, so as to avoid covering the other visual content. A good plan is to stick to time, location and name of the event (ideally, the name would be self-explanatory).
- Use different colors for the text to emphasize certain words and to make sure that the text is visible in contrast with the other visual content. Also choose a font that fits the kind of event you are promoting.
- Be selective with what you post and how often:
    *  Posting several stories about the same thing might get boring and cause the viewers to skip after a couple of them, even if the last ones are about different content.
    * Posting an abundance of stories in a short span of time might make viewers feel overwhelmed and also cause them to skip the stories after the first few ones.