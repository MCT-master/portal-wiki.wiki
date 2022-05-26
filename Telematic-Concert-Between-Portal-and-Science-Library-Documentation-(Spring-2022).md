## **Telematic Interactive Systems**

The set up for the second part of the concert mainly focus on generating and processing audio data in real-time while interacting with two types of program in two different locations.

**Motion Controlled Interactive System**
![blogpost](https://mct-master.github.io/motion-tracking/2022/05/20/hughav-mo-cap-reconfigurations.html) 

**Gestural Interactions for Multi-parameter Audio Control**

To recognize hand gestures, we use the Python library [Mediapipe](https://pypi.org/project/mediapipe/), a simple way to build world-class ML solutions and applications. [MediaPipe Hands](https://google.github.io/mediapipe/solutions/hands) is a high-fidelity hand and finger tracking solution. It employs machine learning (ML) to infer 21 3D landmarks of a hand from just a single frame. That way, the user can use the index finger to trigger audio effects. Moreover, using [Open Sound Control](https://pypi.org/project/python-osc/) server and client implementations in Python, this makes it possible to send UDP packets from Python to Pure Data, to finally output audio from the soundcard of the computer. The hand gestures are thus used as controllers for the multi-parameter audio effects (pitch, reverb, delay and modulation) in Pure Data.

<figure style="float: none">
   <img src="src="https://raw.githubusercontent.com/MCT-master/mct-master.github.io/master/assets/image/2022_05_21_joachipo_webcam.png" alt="Gestural Interactions" title="" width="auto"/>
   <figcaption><i>Gestural Interactions for Multi-parameter Audio Control</i></figcaption>
</figure>

Code and instructions for setting up the program can be found [here](https://github.com/joachimpoutaraud/real-time-hand-gesture-recognition-for-audio-processing).
