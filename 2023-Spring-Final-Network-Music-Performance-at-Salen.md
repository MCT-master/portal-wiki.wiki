# Introduction

For our final concert this semester we collaborated with composer [Doug Van Nort](https://dvntsea.com/) as part of his intercontinental performance "Dispersionology and Other Tales".

# Latency Measurements



# Performers and Instruments

We performed with variety of instruments and techniques covering a wide spectral range in addition to the balance between tone and noise. Some of the instruments ran through laptop-based effects and then out to the mixer via audio interfaces, while others directly connected to the mixer. All were routed to JackTrip to be sent to the performers and audiences in other locations.

| Performer        | Instrument          |
|------------------|---------------------|
| Fabian           | No-Input Mixing     |
| Aysima           | Accordion           |
| Emin             | Ney Flute           |
| Alex             | Electronics         |
| Nino             | Vocal with effects  |
| Kristian         | Experimental Guitar |
| Kristin Nordeval | Vocals              |

__No-input mixing__ A no-input mixer was used. The signal from the mixer was sent out through the headphones output to a DI-box. On the midas mixer the signal was heavily limited since the no-input mixer is quite uncontrollable and is prone to suddenly jump in volume.  To minimise this problem we engaged the compressor on the Midas for this channel, setting a very high ratio for it to essentially be a brick wall limiter.

__Accordion__ Was miked with a dynamic microphone 

__Electronics__ Alex used a small Eurorack modular synthesiser system running through delay and reverb pedals.

__Vocal with effects running through Ableton__

__Guitar (Extended Techniques)__ - Kristian explored unorthodox techniques for acoustic guitar, laying the instrument flat, using a bottleneck to slide along the strings, tap the body of the instrument etc.  This was run through an effects chain in Ableton Live. Because of the low output and high noise floor of this signal, it was necessary to use an upward expander/gate to ensure the instrument did not generate background noise while not being played.

__Ney, running through Ableton__ - We miked up the Ney with a shutgun microphone running into a laptop with Ableton Live with a combination of Reverb, Tremolo, Grain delay, and stereo panning effects.

__Vocals__ - Kristin Nordeval's clean vocal input was directly routed to the mixer.

# Audio Routing

Routing for this performance had to allow for several requirements:

- Creating and sending a stereo sub-mix of our instruments to the JackTrip server
- Receiving the remote signal from JackTrip
- Sending a master mix to the audience in Salen
- Locally monitoring our own signals for foldback
- Monitoring remote signals via foldback
- Sending the local sub-mix to a portable recorder

This diagram sets out the audio signal routing for this performance. 

![dispersionplot](https://github.com/MCT-master/portal-wiki/assets/111791706/06dd9a69-cf63-47f1-afb9-12473396b3e4)

The key difficulty here was allowing for a local FOH mix, sending signals over Jacktrip and monitoring all at once without creating a feedback loop. A sub-mix, with only our local instruments had to be created on a stereo bus and sent to the NMP mixer. This was then routed to the GROUPS on the NMP mixer. Groups 1 & 2, containing only the local instrument sub-mix, were then sent to the inputs of the ADA8200 to be sent over Jacktrip.  Groups 3 & 4 were used to record a feed of the local instruments.  The Jacktrip monitor signal,  which is normal to inputs 15 & 16 were sent to the MAIN OUTPUTS of the NMP mixer.  This was then connected to inputs on the Midas.  In practice, we could have bypassed use of the NMP mixer and simply connected directly to the ADA8200 from the Midas.  Indeed, using two mixers made the audio routing much more complex and care had to taken to not create feedback loops within the system. However, it was practical to use many of the pre-routed connections in the kit, as well as being able to easily tap a second feed of the local signals from the groups for recording.  With this routing in place, FOH mixes, monitor mixes, and the mix sending to Jacktrip could be controlled on faders and bus sends as per normal audio engineering practice.

