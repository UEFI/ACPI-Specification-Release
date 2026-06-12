.. highlight:: none

.. _ambient-light-sensor-device:

Ambient Light Sensor Device
-------------------------------------

The following section illustrates the operation and definition of the
control method-based Ambient Light Sensor (ALS) device.

The ambient light sensor device can optionally support power management
objects (e.g. \_PS0, \_PS3) to allow the OS to manage the device's power
consumption.

The Plug and Play ID of an ACPI control method ambient light sensor
device is ACPI0008.

.. list-table:: **Control Method Ambient Light Sensor Device**
   :name: control-method-ambient-light-sensor-device
   :widths: 15 85

   *
     - **Object**
     - **Description**
   *
     - \_ALI
     - The current ambient light illuminance reading in lux (lumen per square meter). [Required]
   *
     - \_ALC
     - The current ambient light color chromaticity reading, specified using x and y coordinates per the CIE Yxy color model. [Optional]
   *
     - \_ALT
     - The current ambient light color temperature reading in degrees Kelvin. [Optional]
   *
     - \_ALR
     - Returns a set of ambient light illuminance to display brightness mappings that can be used by an OS to calibrate its ambient light policy. [Required]
   *
     - \_ALP
     - Ambient light sensor polling frequency in tenths of seconds. [Optional]
	 

.. _ambinet-light-sensor-overview:

Overview
###########

This definition provides a standard interface by which the OS may query
properties of the ambient light environment the system is currently
operating in, as well as the ability to detect meaningful changes in
these values when the environment changes. Two ambient light properties
are currently supported by this interface: illuminance and color.

Ambient light illuminance readings are obtained via the \_ALI method.
Illuminance readings indicate the amount of light incident upon (falling
on) a specified surface area. Values are specified in lux (lumen per
square meter) and give an indication of how "bright" the environment is.
For example, an overcast day is roughly 1000 lux, a typical office
environment 300-400 lux, and a dimly-lit conference room around 10 lux.

A possible use of ambient light illuminance data by the OS is to
automatically adjust the brightness (or luminance) of the display device
- e.g. increase display luminance in brightly-lit environments and
decrease display luminance in dimly-lit environments. Note that
Luminance is a measure of light radiated (reflected, transmitted, or
emitted) by a surface, and is typically measured in nits. The \_ALR
method provides a set of ambient light illuminance to display luminance
mappings that can be used by an OS to calibrate its policy for a given
platform configuration.

Ambient light color readings are obtained via the \_ALT and/or \_ALC
methods. Two methods are defined to allow varying types/complexities of
ambient light sensor hardware to be used. \_ALT returns color
temperature readings in degrees Kelvin. Color temperature values
correlate a light source to a standard black body radiator and give an
indication of the type of light source present in a given environment
(e.g. daylight, fluorescent, incandescent). ALC returns color
chromaticity readings per the CIE Yxy color model. Chromaticity x and y
coordinates provide a more straightforward indication of ambient light
color characteristics. Note that the CIE Yxy color model is defined by
the International Commission on Illumination (abbreviated as CIE from
its French title Commission Internationale de l'Eclairage) and is based
on human perception instead of absolute color.

A possible use of ambient light color data by the OS is to automatically
adjust the color of displayed images depending on the environment the
images are being viewed in. This may be especially important for
reflective/transflective displays where the type of ambient light may
have a large impact on the colors perceived by the user.


.. _ali-ambient-light-illuminance:

\_ALI (Ambient Light Illuminance)
####################################

This control method returns the current ambient light illuminance
reading in lux (lumen per square meter). Expected values range from ~1
lux for a dark room, ~300 lux for a typical office environment, and
10,000+ lux for daytime outdoor environments - although readings may
vary depending on the location of the sensor to the light source.
Special values are reserved to indicate out of range conditions (see
below).

**Arguments:**

   None

**Return Value:**

   An Integer containing the ambient light brightness in lux (lumens per square meter)

      0 - The current reading is below the supported range or sensitivity of the sensor.

      Ones (-1) - The current reading is above the supported range or
      sensitivity
      of the sensor.

      Other values - The current ambient light brightness in lux (lumens per
      square meter)


.. _alt-ambient-light-temperature:

\_ALT (Ambient Light Temperature)
##################################

This optional control method returns the current ambient light color
temperature reading in degrees Kelvin (°K). Lower color temperatures
imply warmer light (emphasis on yellow and red); higher color
temperatures imply a colder light (emphasis on blue). This value can be
used to gauge various properties of the lighting environment - for
example, the type of light source. Expected values range from ~1500°K
for candlelight, ~3000°K for a 200-Watt incandescent bulb, and ~5500°K
for full sunlight on a summer day - although readings may vary depending
on the location of the sensor to the light source. Special values are
reserved to indicate out of range conditions (see below).

**Arguments:**

   None

**Return Value:**

      An Integer containing the ambient light temperature in degrees Kelvin

      0 - The current reading is below the supported range or sensitivity of the sensor

      Ones (-1) - The current reading is above the supported range or sensitivity of the sensor

      Other values - The current ambient light temperature in degrees Kelvin


.. _alc-ambient-light-color-chromaticity:

\_ALC (Ambient Light Color Chromaticity)
##########################################

This optional control method returns the current ambient light color
chromaticity readings per the CIE Yxy color model. The x and y
(chromaticity) coordinates are specified using a fixed 10-4 notation due
to the lack of floating point values in ACPI. Valid values are within
the range 0 (0x0000) through 1 (0x2710). A single 32-bit integer value
is used, where the x coordinate is stored in the high word and the y
coordinate in the low word. For example, the value 0x0C370CDA would be
used to specify the white point for the CIE Standard Illuminant D65 (a
standard representation of average daylight) with x = 0.3127 and y =
0.3290. Special values are reserved to indicate out of range conditions
(see below).

**Arguments:**

   None

**Return Value:**

  An Integer containing the ambient light temperature in degrees Kelvin

      0 - The current reading is below the supported range or sensitivity of the sensor

      Ones (-1) - The current reading is above the supported range or sensitivity of the sensor

      Other values - The current ambient light color chromaticity x and y coordinate values, per the CIE Yxy color model


.. _alr-ambient-light-response:

\_ALR (Ambient Light Response)
################################

This object evaluates to a package of ambient light illuminance to
display luminance mappings that can be used by an OS to calibrate its
ambient light policy for a given sensor configuration. The OS can use
this information to extrapolate an ALS response curve - noting that
these values may be treated differently depending on the OS
implementation but should be used in some form to calibrate ALS policy.

**Arguments:**

  None

**Return Value:**

A variable-length Package containing a list of luminance mapping
Packages. Each mapping package consists of two Integers.

The return data is specified as a package of packages, where each tuple
(inner package) consists of the pair of Integer values of the form::

   {<display luminance adjustment>, <ambient light illuminance>}

Package elements should be listed in monotonically increasing order
based upon the ambient light illuminance value (the Y-coordinate on the
graph) to simplify parsing by the OS.

Ambient light illuminance values are specified in lux (lumens per square
meter). Display luminance (or brightness) adjustment values are
specified using relative percentages in order simplify the means by
which these adjustments are applied in lieu of changes to the user's
display brightness preference. A value of 100 is used to indicate no
(0%) display brightness adjustment given the lack of signed data types
in ACPI. Values less than 100 indicate a negative adjustment (dimming);
values greater than 100 indicate a positive adjustment (brightening).
For example, a display brightness adjustment value of 75 would be
interpreted as a -25% adjustment, and a value of 110 as a +10%
adjustment.

.. figure:: Images/ACPIdefined_Devices_and_DeviceSpecificObjects-2.png
   :name: a-five-point-als-response-curve
   :scale: 70 %
   
   **A five-point ALS Response Curve**

The figure above illustrates the use of five points to approximate an example response
curve, where the dotted line represents an approximation of the desired
response (solid curve). Extrapolation of the values between these points
is OS-specific - although for the purposes of this example we'll assume
a piecewise linear approximation. The ALS response curve (_ALR) would be
specified as follows:

.. Code-block::

   Name(_ALR, Package() {
      Package{70, 0},    // Min      ( -30% adjust at 0 lux)
      Package{73, 10},   //          ( -27% adjust at 10 lux)
      Package{85, 80},   //          ( -15% adjust at 80 lux)
      Package{100,300},  // Baseline ( 0% adjust at 300 lux)
      Package{150,1000}  // Max      ( +50% adjust at 1000 lux)
   })


Within this data set exist three points of particular interest:
baseline, min, and max. The baseline value represents an ambient light
illuminance value (in lux) for the environment where this system is most
likely to be used. When the system is operating in this ambient
environment the ALS policy will apply no (0%) adjustment to the default
display brightness setting. For example, given a system with a 300 lux
baseline, operating in a typical office ambient environment (~300 lux),
configured with a default display brightness setting of 50% (e.g. 60
nits), the ALS policy would apply no backlight adjustment, resulting in
an absolute display brightness setting of 60 nits.

Min and max are used to indicate cutoff points in order to prevent an
over-zealous response by the ALS policy and to influence the policy's
mode of operation. For example, the min and max points from the figure
above would be specified as (70,0) and (150,1000) respectively - where
min indicates a maximum negative adjustment of 30% and max represents a
maximum positive adjustment of 50%. Using a large display brightness
adjustment for max allows an ALS response that approaches a fully-bright
display (100% absolute) in very bright ambient environments regardless
of the user's display brightness preference. Using a small value for max
(e.g. 0% @ 300 lux) would influence the ALS policy to limit the use of
this technology solely as a power-saving feature (never brighten the
display). Conversely, setting min to a 0% adjustment instructs ALS
policy to brighten but never dim.

A minimum of two data points are required in the return package,
interpreted as min and max. Note that the baseline value does not have
to be explicitly stated; it can be derived from the response curve.
Addition elements can be provided to fine-tune the response between
these-points. The following figure illustrates the use of two data points
to achieve a response similar to (but simpler than) that described in the five-point ALS response curve example.

.. figure:: Images/ACPIdefined_Devices_and_DeviceSpecificObjects-3.png
   :name: a-two-point-als-response-curve
   :scale: 70 %

   **A two-point ALS Response Curve**

This example lacks an explicit baseline and includes a min with an
ambient light value above 0 lux. The baseline can easily be extrapolated
by ALS Policy (e.g. 0% adjustment at ~400 lux). All ambient light
brightness settings below min (20 lux) would be treated in a similar
fashion by ALS policy (e.g. -30% adjustment). This two-point response
curve would be modeled as:

.. Code-block::

   Name(_ALR, Package() {
      Package{70, 30},   // Min  ( -30% adjust at 30 lux)
      Package{150,1000}  // Max  ( +50% adjust at 1000 lux)
   })

This model can be used to convey a wide range of ambient light to
display brightness responses. For example, a transflective display - a
technology where illumination of the display can be achieved by
reflecting available ambient light, but also augmented in dimly-lit
environments with a backlight - could be modeled as illustrated in the following figure.

.. figure:: Images/ACPIdefined_Devices_and_DeviceSpecificObjects-4.png
   :name: example-response-curve-for-a-transflective-display
   :scale: 70 %

   **Example Response Curve for a Transflective Display**

This three-point approximation would result in an ALS response that
allows the backlight to increase as the ambient lighting decreases. In
this example, no backlight adjustment is needed in bright environments
(1000+ lux), maximum backlight may be needed in dim environments (~30
lux), but a lower backlight setting may be used in a very-dark room (~0
lux) - resulting in an elbow around 30 lux. This response would be
modeled in \_ALR as follows:

.. Code-block::

   Name(_ALR, Package() {
      Package{180, 0} ( +80% adjust at 0 lux)
      Package{200, 30},  // Max  (+100% adjust at 30 lux)
      Package{0, 1000},  // Min  ( 0% adjust at 1,000 lux)
   })

Note the ordering of package elements: monotonically increasing from the
lowest ambient light value (0 lux) to the highest ambient light value
(1000 lux).

The transflective display example also highlights the need for non-zero
values for the user's display brightness preference - which we'll refer
to as the reference display brightness value. This requirement is
derived from the model's use of relative adjustments. For example,
applying any adjustment to a 0% reference display brightness value
always results in a 0% absolute display brightness setting. Likewise,
using a very small reference display brightness (e.g. 5%) results in a
muted response (e.g. +30% of 5% = 6.5% absolute). The solution is to
apply a reasonably large value (e.g. 50%) as the reference display
brightness setting - even in the case where no backlight is applied.
This allows relative adjustments to be applied in a meaningful fashion
while conveying to the user that the display is still usable (via
reflected light) under typical ambient conditions.

The OS derives the user's display brightness preference (this reference
value) either from the Brightness Control Levels (_BCL) object or
another OS-specific mechanism (see :numref:`relationship-to-backlight-control-methods`). 


.. _alp-ambient-light-polling:

\_ALP (Ambient Light Polling)
##############################

This optional object evaluates to a recommended polling frequency (in
tenths of seconds) for this ambient light sensor. A value of zero - or
the absence of this object when other ALS objects are defined -
indicates that OSPM does not need to poll the sensor in order to detect
meaningful changes in ambient light (the hardware is capable of
generating asynchronous notifications).

The use of polling is allowed but strongly discouraged by this
specification. OEMs should design systems that asynchronously notify
OSPM whenever a meaningful change in the ambient light occurs--relieving
the OS of the overhead associated with polling.

This value is specified as tenths of seconds. For example, a value of 10
would be used to indicate a 1 second polling frequency. As this is a
recommended value, OSPM will consider other factors when determining the
actual polling frequency to use.

**Arguments:**

   None

**Return Value:**

   An Integer containing the recommended polling frequency in tenths of
   seconds

      0 - Polling by the host OS is not required

      Other - The recommended polling frequency in tenths of seconds


.. _ambient-light-sensor-events:

Ambient Light Sensor Events
#############################

To communicate meaningful changes in ALS illuminance to OSPM, AML code
should issue a Notify(als_device, 0x80) whenever the lux reading changes
more than 10% (from the last reading that resulted in a notification).
OSPM receives this notification and evaluates the \_ALI control method
to determine the current ambient light status. The OS then adjusts the
display brightness based upon its ALS policy (derived from \_ALR).

The definition of what constitutes a meaningful change is left to the
system integrator, but should be at a level of granularity that provides
an appropriate response without overly taxing the system with
unnecessary interrupts. For example, an ALS configuration may be tuned
to generate events for all changes in ambient light illuminance that
result in a minimum ±5% display brightness response (as defined by
\_ALR).

To communicate meaningful changes in ALS color temperature to OSPM, AML
code should issue a Notify(als_device, 0x81) whenever the lux reading
changes more than 10% (from the last reading that resulted in a
notification). OSPM receives this notification and evaluates the \_ALT
and \_ALC control method to determine the current ambient light color
temperature.

To communicate meaningful changes in ALS response to OSPM, AML code
should issue a Notify(als_device, 0x82) whenever the set of points used
to convey ambient light response has changed. OSPM receives this
notification and evaluates the \_ALR object to determine the current
response points.


.. _relationship-to-backlight-control-methods:

Relationship to Backlight Control Methods
###########################################

The Brightness Control Levels (_BCL) method - described in section 0 -
can be used to indicate user-selectable display brightness levels. The
information provided by this method indicates the available display
brightness settings, the recommended default brightness settings for AC
and DC operation, and the absolute maximum and minimum brightness
settings. These values indirectly influence the operation of the OSPM's
ALS policy.

Display brightness adjustments produced by ALS policy are relative to
the current user backlight setting, and the resulting absolute value
must be mapped (rounded) to one of the levels specified in \_BCL. This
introduces the requirement for fine-grain display brightness control in
order to achieve a responsive ALS system - which typically materializes
as a need for additional entries in the \_BCL list in order to provide
reasonable resolution to the OS (e.g. 3-10% granularity). Note that user
brightness controls (e.g. hotkeys) are not required to make use of all
levels specified in \_BCL.
