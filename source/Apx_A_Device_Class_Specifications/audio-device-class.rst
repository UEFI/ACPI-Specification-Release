.. sectnum:: 
   :prefix: A-
   :start: 4

.. _audio-device-class:

Audio Device Class
-----------------------

The requirements expressed in this section apply to audio devices

.. _power-state-definitions:

Audio Device Power State Definitions
#####################################

**Table A-3: Audio Device Power State Definitions**

.. list-table:: 
   :widths: 10 15 75

   *
     - **State**
     - **Status**
     - **Definition**
   *
     - D0
     - Required
     - Power is on. Device is operating.
   *
     - D1
     - Optional
     - Power consumption is less than D0 state. Device must be able to transition between D0 and D1 states within 100 ms. No audio samples may be lost by entering and leaving this state.
   *
     - D2
     - Required
     - Power consumption is less than D0 state. Device must be able to transition between D0 and D2 states within 100 ms. Audio samples may be lost by entering and leaving this state.
   *
     - D3
     - Required
     - The device is completely off or drawing minimal power. For example, a stereo will be off, but a light-emitting diode (LED) may be on and the stereo may be listening to IR commands.

If a device is in the D1 or D2 state it must resume within 100 ms. A
device in the D3 state may take as long as it needs to power up. It is
the responsibility of the policy owner to advertise to the system how
long a device requires to power up.

All audio devices must be capable of D0, D2 and D3 states. It is
desirable that an audio device be capable of D1 state. The difference
between D1 and D2 is that a device capable of D1 can maintain complete
state information in reduced power mode. The policy owner or other
software must save all states for D2-capable devices. Some audio samples
may be lost in transitioning into and out of the D2 state.

Notice that the D1 state was added to allow digital signal processor
(DSP)-equipped audio hardware to exploit low-power modes in the DSP. For
example, a DSP may be used to implement Dolby AC-3 Decode. When paused
it stops playing audio, but the DSP may contain thousands of bytes worth
of state information. If the DSP supports a low-power state, it can shut
down and later resume from exactly the audio sample where it paused
without losing state information.


.. _audio-device-power-management-policy:

Audio Device Power Management Policy
#####################################

For the purpose of the following state transition policy, the following
device-specific operational states are defined:

-  **Playing**. Audio is playing.
-  **Recording**:
-  **Foreground**. Normal application is recording. Recording is considered
   foreground unless specifically designated low priority.
-  **Background**. Speech recognition or speech activity detection is
   running. Recording may be preempted by foreground recording or
   playing. Any audio recording may be designated as background.
-  **Full Duplex**. Device is simultaneously playing and recording.
-  **Paused**. File handle is open. Only devices that are playing,
   foreground recording or in full duplex operation may be paused.
   Background recording may not be paused. State is static and never
   lost. The paused state assumes that a device must transition to the
   resumed state rapidly. Playing or recording must be resumed within
   100 ms. No audio samples may be lost between the device is paused and
   later resumed.
-  **Closed**. No file handle is open.

**Table A-4: Audio Device Power Management Policy**

.. list-table:: 
   :widths: 10 10 80

   *
     - **Present State**
     - **Next State**
     - **Cause**
   *
     - D3
     - D0
     - Audio device moves from closed to open state or paused when the device receives the resume command.
   *
     - D0
     - D1
     - Audio device receives pause command. If device is D1 capable, this state is preferred. If not, the device driver will preserve context, and the device will be set to D2.
   *
     - D2/D1
     - D0
     - Audio device receives a resume command.
   *
     - D0
     - D2
     - Audio device is closed. Audio inactivity timer started.
   *
     - D2
     - D3
     - Audio inactivity timer expires.
   *
     - D0
     - D3
     - Audio device is in background record mode and receives power-down command.

When an audio device is in the D0 state it will refuse system requests
to transition to D3 state unless it is in background record mode. When
an audio device is paused (D1 or D2) and it receives a request to
transition to the D3 state, it will save the state of the audio device
and transition to the D3 state.

Since multimedia applications often open and close audio files in rapid
succession, it is recommended that an inactivity timer be employed by
the policy owner to prevent needless shutdowns (D3 transitions) of the
audio hardware. For example, frequent power cycling may damage audio
devices powered by vacuum tubes.

.. _audio-device-wake-events:

Audio Device Wake Events
#########################

An audio device may be a wake device. For example, a USB microphone
designed for security applications might use the USB wake mechanism to
signal an alarm condition.

.. _audio-device-minimum-power-capabilities:

Audio Device Minimum Power Capabilities
########################################

All audio devices must be capable of D0, D2 and D3 power states. If the
device is capable of maintaining context while in a low-power state it
should advertise support for D1. Transitional latency for the D2 or D3
states must be less than 100 ms. There are no latency restrictions for
D3 transitions, but the policy owner should advertise the amount of time
required.

