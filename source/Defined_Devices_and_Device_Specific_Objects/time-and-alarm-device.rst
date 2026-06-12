.. highlight:: none

.. _time-and-alarm-device:

Time and Alarm Device
-------------------------------

The following sections define the operation and definition of the
optional control method-based Time and Alarm device, which provides a
hardware independent abstraction and a more robust alternative to the
Real Time Clock (RTC) (See :ref:`pcat-rtccmos-devices`.)

The time capabilities of the time and alarm device maintain the time of
day information across platform power transitions, and keep track of
time even when the platform is turned off. It is expected that the time
on the platform will be consistent when different firmware interfaces
are used to query the platform time. For example, a UEFI call to get the
time should return the same time as if the OSPM used the time and alarm
device at the same point in time.

The Time and Alarm device can optionally support power management
objects (e.g. _PS0, _PS3) to allow the OS to manage the device's power
consumption.

The Time and Alarm device must support control method _PRW for being
enabled to wake up the system. It might support _DSW or _PSW to
provide the functionality to enable or disable the device's ability to
wake a sleep system. On Hardware-reduced ACPI platforms, _PRW is only
required if the device depends on ACPI-defined power resources. _PRW's
*GPEInfo* structure is ignored by OSPM. For enabling Wakeup, _DSW and
_SxW are used, and the wakeup event is signaled by the GPIO-signaled
ACPI event mechanism (see :numref:`gpio-signaled-acpi-events`).

The Plug and Play ID of the Time and Wake Alarm device is ACPI000E.

.. list-table:: **Time and Alarm Device**
   :name: time-and-alarm-device-table
   :widths: auto

   *
     - **Object**
     - **Description**
   *
     - \_GCP
     - Get the capabilities of the time and alarm device
   *
     - \_GRT
     - Get the Real time
   *
     - \_SRT
     - Set the Real time
   *
     - \_GWS
     - Get Wake status
   *
     - \_CWS
     - Clear Wake Status
   *
     - \_STP
     - Sets expired timer wake policy for the specified timer.
   *
     - \_STV
     - Sets the value in the specified timer.
   *
     - \_TIP
     - Returns the current expired timer policy setting of the specified timer.
   *
     - \_TIV
     - Returns the remaining time of the specified timer.
	 

.. _time-and-alarm-device-overview:

Overview
##########

The Time and Alarm device provides an alternative to the real time clock
(RTC), which is defined as a fixed feature hardware device. The wake
timers allow the system to transition from the S3 (or optionally S4/S5)
state to S0 state after a time period elapses. In comparison with the
Real Time Clock (RTC) Alarm, the Time and Alarm device provides a larger
scale of flexibility in the operation of the wake timers, and allows the
implementation of the time source to be abstracted from the OSPM.

Time and Alarm device provides the OSPM with a firmware abstraction of
time and alarm services that can be applicable to a variety of hardware
designs. The methods for setting and getting real time provide an
alternative to the (RTC).

Time and Alarm devices that implement AC/DC wake service contain two
programmable timers that can be configured to wake the system depending
on the platform's current power source (AC or DC) when the timers
expire. The two timers, which are referred to as the AC timer and the DC
timer, are independent in that they are individually programmable and
applicable without interfering each other. Each of the timers can be
programmed with the number of seconds to elapse from the time the timer
is programmed until a wake is requested. When a timer expires, the Time
and Alarm device decides whether to wake the system based on the current
power source. If the current power source is consistent with the timer
type that expired, a wake signal will be asserted. Otherwise, the wake
signal will not be asserted.

Time and Alarm devices that implement the AC only (power independent)
wake contain one programmable timer that can be configured to wake up
the system regardless of the platform's power source when the timer
expires. To simplify the programming interface the AC wake will use the
AC timer portion of the AC/DC wake; writes to the DC timer when AC only
wake is supported will be ignored.

To simplify the programming interface for the time and alarm device,
timer expiration events will persist. This means that if the OSPM
programs a wake timer that expires before the OSPM completes the
transition into S3 (or S4/S5 if supported) the time and alarm device
will wake the system immediately after the OSPM completes the
transition. :numref:`system-transitions-with-wakealarm-timer` illustrates this behavior.


.. figure:: Images/ACPIdefined_Devices_and_DeviceSpecificObjects-6.png
   :name: persistence-of-expired-timer-events
   :scale: 80 %

   **Persistence of expired timer events**

The time and alarm device will provide the OSPM with an interface to
query the status of the wake timers and discover what timers have
expired. This interface enables the OSPM to discover the wake source.
The status of wake timers can be reset by setting the wake alarm; the
OSPM may clear the alarm status using the clear wake status method. All
expired wake timer must be cleared if the OSPM requires the platform to
stay in S3 (S4/S5), otherwise the expired timers will immediately wake
up the system.

For the AC/DC wake services, and in case the current power source is
inconsistent with the timer type that expires, an expired timer wake
policy value, in units of seconds, is defined that enables the time and
alarm device to wake the system when the power source corresponding to
the expired timer becomes active (wake either immediately, after some
time period, or never). The expired timer wake policy is applicable only
on devices that support AC/DC wake and only when the timer expires and
the power source is not consistent with the timer type. The expired
timer policy is applied in conjunction with expired timer persistence
described earlier.

For example, if a mobile platform programs the AC timer to be 2 hours
long and DC timer to be 4 hours long and then transitions from the S0
state to S3 state at 1:00 AM, the AC timer is set to expire at 3:00 AM
and the DC timer is set to expire at 5:00 AM. For the AC Timer, a
expired timer wake policy value is programmed as 60 seconds.

If the platform is unplugged from AC power at 1:40 AM and remains
unplugged, the Time and Alarm Device will not wake up the system at 3:00
AM. If the platform remains on DC power until 5:00 AM when the DC timer
expires, a wake signal will then be asserted. The following graph
illustrates the above example.


.. figure:: Images/ACPIdefined_Devices_and_DeviceSpecificObjects-7.png
   :name: system-transitions-with-wakealarm-timer
   :scale: 80 %

   **System transitions with WakeAlarm — Timer**


If the AC power is plugged in again at 4:00 AM, then the system will be
woken up at 4:01 AM due to the AC expired timer wake policy value
setting. The following graph illustrates this.


.. figure:: Images/ACPIdefined_Devices_and_DeviceSpecificObjects-8.png
   :name: system-transitions-with-wakealarm-policy
   :scale: 80 %

   **System transitions with WakeAlarm — Policy**
   

The Time and Alarm device can support a range of services, the OSPM
evaluates the \_GCP object to get the supported capabilities of the
device. If the capabilities indicate that the device supports time
services, the OSPM evaluates the \_GRT and \_SRT objects to get and set
time respectively.

If alarm services are supported by the device, the OSPM evaluates the
\_STV object to program both the AC and DC timer values. The values,
which are in units of seconds, indicate the elapsed time before the
timer expires. OSPM evaluates the \_TIV object to read the current AC
and DC timer values (seconds remaining until expiration).

OSPM evaluates the \_STP object to set timer policies for both the AC
and DC timers OSPM reads the current timer policy by evaluating the
\_TIP object, which return policy settings for both the AC and DC timer.

The OSPM evaluates the \_GWS object to identify expired timers that may
have waked the platform. The OSPM must evaluate the \_CWS object to
clear any expired timer events that can prevent the system from
performing a sleep transition according the expired timer wake policy,
and the expired timer persistence described above.

The Time and Alarm device, if implemented with wake support, must
support waking up the system from S3. Waking from S4/S5 support is
optional.


.. _gcp-get-capability:

_GCP (Get Capability)
#######################

This object is required and provides the OSPM with a bit mask of the
device capabilities. The device can implement the time function in
addition to the wake function. The capabilities bitmask will indicate to
the OSPM what support is implemented. If the platform implements both AC
and DC timers then it is capable of waking up based on the power source.

**Arguments:(0)**

**Return Value:**

   A 32-bit integer containing a result bitmask as follows:

   Bit [0] - 1 = AC wake implemented, 0 = not supported
   
   Bit [1] - 1 = DC wake implemented, 0 = not supported
   
   Bit [2] - 1 = Get/Set real time features implemented, 0 = not supported
   
   Bit [3] - 1 = Real time accuracy in milliseconds, 0 = Real time accuracy in seconds
   
   Bit [4] - 1 = \_GWS returns correct values for wakes from S4/S5 caused by timer. 0 = not supported
   
   Bit [5] - 1 = Wake supported from S4 on AC, 0 = Wake not supported from S4 on AC
   
   Bit [6] - 1 = Wake supported from S5 on AC, 0 = Wake not supported from S5 on AC
   
   Bit [7] - 1 = Wake supported from S4 on DC, 0 = Wake not supported from S4 on DC
   
   Bit [8] - 1 = Wake supported from S5 on DC, 0 = Wake not supported from S5 on DC
   
   Bit [9] to Bit [31] are reserved and must be 0.


.. _grt-get-real-time:

_GRT (Get Real Time)
#######################

This object is required if the capabilities bit 2 is set to 1. The OSPM
can use this object to get time. The return value is a buffer containing
the time information as described below.

**Arguments: (0)**

**Return Value:**

A buffer containing the time information, in the following format:

.. Code-block::

         Buffer(){
         WORD Year;                 // 1900 - 9999
         BYTE Month;                // 1 - 12
         BYTE Day;                  // 1 - 31
         BYTE Hour;                 // 0 - 23
         BYTE Minute;               // 0 - 59
         BYTE Second:               // 0 - 59
         BYTE Valid;                // 0 - Time is not valid (request failed); 1 - Time is valid
         WORD milliseconds,         // 1-1000
         WORD TimeZone;             // -1440 to 1440 or 2047 (unspecified)
         BYTE Daylight;
         BYTE Pad2[3];              // Reserved, must be zero
         }


.. _srt-set-real-time:

\_SRT (Set Real Time)
#######################

This object is required if the capabilities bit 2 is set to 1. The OSPM
can use this object to set the time. The argument is a buffer containing
the time information, as defined above.

**Arguments: (1)**

   A buffer containing the time information, in the following format:

         .. Code-block::

            Buffer(){
            WORD Year;                 // 1900 - 9999
            BYTE Month;                // 1 - 12
            BYTE Day;                  // 1 - 31
            BYTE Hour;                 // 0 - 23
            BYTE Minute;               // 0 - 59
            BYTE Second;               // 0 - 59
            BYTE Pad1;
            WORD milliseconds,         // 1-1000
            WORD TimeZone;             // -1440 to 1440 or 2047 (unspecified)
            BYTE Daylight;
            BYTE Pad2[3];              // Reserved, must be zero
            }

**Return Value:**

   An Integer:

      0 - success
      0xFFFFFFFF- Failed

.. Note:: Time is maintained using a battery backed time device (e.g. a real time clock).

.. Note:: The time will always be local time; the time zone value can be used to determine the offset from UTC.

.. Note:: Time zone field is the number of minutes that the local time lags behind the UTC time. (i.e. time zone = UTC - local time). The time zone is in 2's complement format.

.. Note:: Time zone value of 2047, means that time zone value is not specified, and no relation to UTC can be inferred.

.. Note:: Daylight is a bitmask containing the daylight savings time information for the time, as follows:

   Bit [0]: 1 = the time is affected by daylight savings time, 0= time is
   not affected by daylight savings. This value does not indicate that the
   time has been adjusted for daylight savings time. It indicates only that
   it should be adjusted when the time enters daylight savings time.

   Bit [1]: 1= the time has been adjusted for daylight savings time, 0= the
   time hasn't been adjusted for daylight savings.

   All other bits must be zero.

When entering daylight saving time, if the time is affected, but hasn't
been adjusted (DST = 1), use the new calculation:

-  The date/time should be increased by the appropriate amount.
-  The TimeZone should be decreased by the appropriate amount (EX: +480
   changes to +420 when moving from PST to PDT).
-  The Daylight value changes to 3.

When exiting daylight saving time, if the time is affected and has been
adjusted (DST = 3), use the new calculation:

-  The date/time should be decreased by the appropriate amount.
-  The TimeZone should be increased by the appropriate amount.
-  The Daylight value changes to 1.


.. _gws-get-wake-alarm-status:

_GWS (Get Wake alarm status)
##############################

This object is required and enables the OSPM to read the status of wake
alarms. Expired wake timers will wake the platform even if the
transition to a sleep state was completed after the wake timer has
expired. This method enables the OSPM to retrieve the status of wake
timers and clear any of them if needed.

**Arguments: (1)**

   Arg0 - Timer Identifier (Integer (DWORD)): indicates the timer to be cleared:

      0x00000000 - AC Timer

      0x00000001 - DC Timer

**Return Value:**

   An Integer (DWORD) containing current expired timers in bit field

      Bit [0]- 1 = timer expired, 0 = timer did not expired

      Bit [ 1]- 1= timer caused a platform wake, 0 = timer did not cause a platform wake

      Bit [31:2] reserved and should be 0.


.. _cws-clear-wake-alarm-status:

\_CWS (Clear Wake alarm status)
################################

This object is required and enables the OSPM to clear the status of wake
alarms. Expired wake timers will wake the platform even if the
transition to a sleep state was completed after the wake timer has
expired. This method enables the OSPM to clear the status of expired
wake timers.

**Arguments:(1)**

   Arg0 - Timer Identifier (Integer (DWORD)): indicates the timer to be
   cleared:

      0x00000000 - AC Timer

      0x00000001 - DC Timer

**Return Value:**

   An Integer (DWORD) containing current expired timer wake policy:

      0x00000000 - Success

      0x00000001 - Failure


.. _stp-set-expired-timer-wake-policy:

_STP (Set Expired Timer Wake Policy)
######################################

This object is required and sets the expired timer wake policy. The
policy is applied when a corresponding timer expired but the wake signal
was not asserted as a result of the power source. The platform
accumulates elapsed time on the power source and asserts the wake signal
when the elapsed timer on the power source exceeds the expired timer
wake policy value. Power source transitions do not reset the expired
timer wake policy values. When the Wake Alarm device asserts the wake,
the expired timer wake policy values of both the AC timer and DC timer
are reset to 0xFFFFFFFF automatically by hardware.

**Arguments:(2)**

   Arg0 - TimerIdentifier (Integer(DWORD)): indicates the timer to be set:

      0x00000000 - AC Timer

      0x00000001 - DC Timer

   Arg1 - ExpiredTimerWakePolicy (Integer(DWORD)): indicates the expired
   timer wake policy:

      0x00000000 - The timer will wake up the system instantly after the power source changes.
      
      0x00000001 - 0xFFFFFFFE: time between the power source changes and the timer wakes up the system (in units of second).
     
     0xFFFFFFFF - The timer will never wake up the system after the power source changes.

**Return Value:**

   An Integer containing a result code as follows:

      0x00000000 - Succeeded to set the expired timer wake policy.
      
      0x00000001 - Failed to set the timer policy. Actual timer policy unknown.


.. _stv-set-timer-value:

\_STV (Set Timer Value)
########################

This object is required and sets the timer to the specified value. As
defined in \_TIV, the value indicates the number of seconds between the
time when the timer is programmed and the time when it expires. When the
Wake Alarm device asserts the wake signal, the timer value is
automatically reset to 0xFFFFFFFF (disabled).

**Arguments:(2)**

   Arg0 - TimerIdentifier (Integer (DWORD)): indicates the timer to be set:

      0x00000000 - AC Timer
      
      0x00000001 - DC Timer

   Arg1 - TimerValue (Integer): indicates the value to be set.

**Return Value:**

   An Integer containing a result code as follows:

      0x00000000 - Succeeded to set timer value.
      
      0x00000001 - Failed to set timer value. Actual timer value unknown.


.. _tip-expired-timer-wake-policy:

\_TIP (Expired Timer Wake Policy)
##################################

This object is required and returns the current expired timer wake
policy setting of the specified timer.

**Arguments:(1)**

   Arg0 - TimerIdentifier (Integer (DWORD)): indicates the timer to be
   read:

      0x00000000 - AC Timer
      
      0x00000001 - DC Timer

**Return Value:**

   An Integer (DWORD) containing current expired timer wake policy:

      0x00000000 - The timer will wake up the system instantly after the power source changes
      
      0x00000001 - 0xFFFFFFFE: Time between the power source changes and the timer wakes up the system ( in units of seconds)
      
      0xFFFFFFFF - The timer will never wake up the system after the power source changes


.. _tiv-timer-values:

\_TIV (Timer Values)
######################

This object is required and returns the remaining time of the specified
timer before it expires.

**Arguments:(1)**

   Arg0 - TimerIdentifier (Integer(DWORD)): indicates the timer to be read:

      0x00000000 - AC Timer
      
      0x00000001 - DC Timer

**Return Value:**

   An Integer containing the current timer value. A value of 0xFFFFFFFF indicates that the timer is disabled.


.. _acpi-wakeup-alarm-events:

ACPI Wakeup Alarm Events
##########################

The Wake Alarm, device as a generic hardware, supports control methods
\_PSW and \_PRW to wake up the system and issues a Notify(<device>, 0x2)
on the wakeup alarm device.


.. _relationship-to-real-time-clock-alarm:

Relationship to Real Time Clock Alarm
#######################################

Though both of the devices support wakeup timers to wake up system from
sleeping state, they work independently. The Real Time Clock Alarm is
defined as a fixed feature hardware whereas Time and Alarm device is
defined as a generic hardware and can replace or coexist with the real
time clock. OSPM may choose which device to utilize to provide timed
wake capability.


.. _time-and-alarm-device-as-a-replacement-to-the-rtc:

Time and Alarm device as a replacement to the RTC
###################################################

The Time and Alarm device can be an alternative to the RTC on some
platforms where the legacy RTC hardware is not available, on these
platforms the OSPM can use the Time and Alarm device to obtain time and
set wake alarms. For platforms that don't require AC/DC wake service
(e.g. a platform that have one power source only) the AC timer can be
used to provide all the functions that were traditionally provided by
the RTC. Using the capabilities object the Time and Alarm device can
provide a scalable range of services to the OSPM.


.. _relationship-to-uefi-time-source:

Relationship to UEFI time source
#################################

The Time and Alarm device must be driven from the same time source as
UEFI time services. This ensures that the platform has a consistent
value of real time (time of day) and wake alarms. The OSPM can interact
with this value using either ACPI or UEFI.

-  OSPM must use only one runtime interface to configure/query the
   platform alarm(s); undefined behavior may occur if the two wakeup
   interfaces are used on the same hardware.
-  If OSPM is trying to set an alarm using EFI runtime services, the
   alarm should be honored regardless of the power source (i.e. if the
   platform has an independent timer for each power source, they should
   both be configured with that alarm).


.. _example-asl-code:

Example ASL code
#################

The following ASL code serves as an example of how the Time and Alarm
Device could be implemented. It is beyond the capability and the scope
of this specification to provide a complete hardware implementation
example.

**Example 1: Define an ACPI Wake Alarm device**

.. Code-block::

   Device(\_SB.AWAK){
     Name(_HID, "ACPI000E")            //device ID
     Name(_PRW, Package(){...})        //enable or disable to wake up the system
     OperationRegion(CMOP, EmbeddedControl, ...)
     Field(CMOP, ByteAcc, ...){
       // timer status and policies
     }
     Method(_GCP) {
       Return (0x03)                   // Both AC and DC alarms are implemented; 
                                       // Time capability is NOT supported
     }
     Method(_STP, 2){
       If(LEqual(Arg0, 0) {
         Store(Arg1, ...)              // Set AC timer policy
       }
       Else {
         Store(Arg1, ...)              // Set DC timer policy
       }
       Return(0)
     }
     Method(_TIP, 1){
       If(LEqual(Arg0, 1) {
         Store(..., Local0)            // Get DC timer policy
       }
       Else {
         Store(..., Local0)            // Get AC timer policy
       }
       Return (Local0)
     }
     Method(_STV, 2){
       If(LEqual(Arg0, 0) {
         Store(Arg1, ...)              // Set AC timer value
       }
       Else {
        Store(Arg1, ...)               //Set DC timer value
       }
       Return(0)
     } 
     Method(_TIV, 1){
       If(LEqual(Arg0, 1) {
         Store(..., Local0)            //Get DC timer value
       }
       Else {
         Store(..., Local0)            //Get AC timer value
       }
       Return (Local0)
     }
     Method(_GWS, 1){
       If(LEqual(Arg0, 1) {
         Store(..., Local0)            //Get DC timer wake status
       }
       Else {
         Store(..., Local0)            //Get AC timer wake status
       }
       Return (Local0)
     }
     Method(_CWS, 2){
       If(LEqual(Arg0, 0) {
         Store(0, ...)                 //Clear AC Wake status
       }
       Else {
         Store(0, ...)                 //Clear DC Wake status
       }
       Return(0)
     }
   }                                   // end of ACPI Wake Alarm device object
   Scope(\_GPE) {                      // Root level event handlers
     Method(_Lxx){
       Store(One, ...)
       Notify(\_SB.AWA, 0x2)           //notify the OSPM of device wake
     }
   } // end of \_GPE scope


**Example 2: Define an ACPI Real Time device on a HW-Reduced ACPI platform**

.. Code-block::

   Device(\_SB.I2C1)                   //The controller used to access the RTC hardware
   {
     Name (_HID, ...)
     ...                               // Other objects required for this I2C controller
     // Track status of SPB OpRegion availability for this controller
     Name(AVBL, 0)
     Method(_REG,2)
     {
       /* 9 is the OpRegion type for SPB. (8 == GPIO, etc) */
       If (Lequal(Arg0, 9))
       1{
         Store(Arg1, ^AVBL)
       }
     }
   }
   Device(\_SB.TAAD) {                 //The Time and Alarm Device
     Name (_HID, "ACPI000E")
     Scope(\_SB.I2C1)                  //OpRegion declaration must appear under the controller
     {
       OperationRegion(TOP1, GenericSerialBus, 254, 0x100)
       Field(TOP1, BufferAcc, NoLock, Preserve)
       {
         Connection(I2CSerialBusV2(0x4a,,400000,,"\\_SB.I2C1",,,,,)), 
           //Connection to the controller for the following field accesses
         AccessAs(BufferAcc, AttribWord),  //AccessProtocol for the following field(s)
         Y, 8,
         AccessAs(BufferAcc, AttribByte),
         M, 8,
         D, 8,
         H, 8,
         Mi,8,
         S, 8,
         P, 8,
         AccessAs(BufferAcc, AttribWord),
         Ms, 8,
         Tz, 8,
         AccessAs(BufferAcc, AttribByte),
         Dl, 8,
         P2, 8
       }                                 // End of Field
     }                                   // End of Scope
     Method (_GCP, 0x0, NotSerialized)
     {
       Return(0x4)                       //Implements Real Time interface, but no alarms
     }
     Method(_GRT, 0x0, NotSerialized)
     {
       If(LNotEqual(\_SB.TC1.AVBL, 1))   // Verify that SPB OpRegion is available 
                                         // for this access
       {
         Return(0)
       }
       Name(BUFF, Buffer(4){})           // Create SerialBus data buffer as BUFF
       CreateByteField(BUFF, 0x00, STAT) // STAT = Status (Byte)
       CreateWordField(BUFF, 0x02, DATA) // DATA = Data (Byte)
       Name(BUF2,Buffer(0x10){})         // Create buffer to hold the Real Time structure 
                                         //as BUF2
       CreateWordField(BUF2, 0x0,Y)      // Year
       CreateByteField(BUF2,0x2,M)       // Month
       ...
       CreateByteField(BUF2,0xc,Dl)      // Dl
       CreateByteField(BUF2,0xd,P2)      // Pad2
       Store(\_SB.I2C1.Y, BUFF)          // Get each member from the OpRegion and store 
                                         // in the structure
       Store(DATA,Y)
       Store(\_SB.I2C1.M, BUFF)
       Store(DATA,M)
       ...
       Store(\_SB.I2C1.Dl, BUFF)
       Store(DATA,Dl)
       Store(\_SB.I2C1.P2, BUFF)
       Store(DATA,P2)
       Return(BUF2)                        // Success -> return what was last in buffer
     }
     Method(_SRT,0x1, NotSerialized)
     {
       Name(BUFF, Buffer(4){})             // Create SerialBus data buffer as BUFF
       CreateByteField(BUFF, 0x00, STAT)   // STAT = Status (Byte)
       CreateWordField(BUFF, 0x02, DATA)   // DATA = Data (Byte)
         // Verify that SPB OpRegion is available for this access
       If(LNotEqual(\_SB.I2C1.AVBL, 1))
       {
          Return(0)
       }
       CreateWordField(Arg0,0x0,Y)         // Create Fields to access each member of the 
                                           // input data
       ...
       CreateByteField(Arg0,0xd,P2)
       Store(Store(Y, \\_SB.I2C1.Y), BUFF) // Store each input member into the hardware, 
                                           // and set the transaction status into BUFF
       If(LEqual(STAT, 0x00))              // transaction was *NOT* successful
       {
         Return(0xFFFFFFFF)
       }
       ...
       Store(Store(P2, \\_SB.I2C1.P2), BUFF)
       If(LEqual(STAT, 0x00))              // Transaction was \_NOT_successful
       {
         Return(0xFFFFFFFF)
       }
     }
     Name(_DEP, Package() {"\\_SB.I2C1"})  // Identify the OpRegion dependency for 
                                           // this device
   }                                       // End of Time and Alarm Device definition
