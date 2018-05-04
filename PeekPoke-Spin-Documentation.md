
This page contains the **Spin** documentation for the PeekPoke project.

Links:
- Python Documentation: https://github.com/chris-siedell/PeekPoke/wiki/PeekPoke-Python-Documentation/
- Source (has spin file): https://github.com/chris-siedell/PeekPoke
- pip command: `pip install peekpoke` or `pip3 install peekpoke`
- On PyPI: https://pypi.org/project/peekpoke/
- Project Homepage: http://siedell.com/projects/PeekPoke/

## Example

```Spin
con
    _xinfreq = 5_000_000
    _clkmode = xtal1 + pll16x
    cBuffSize = 20   'must be divisible by 4

obj
    peekpoke : "PeekPoke.spin"

var
    long buffer[cBuffSize/4]    'buffer must be long-aligned since it is passed via PAR

pub main
    peekpoke.new(@buffer)
```

## General Comments
The Spin methods below are only for setting up and launching a PeekPoke instance. Once the instance is launched it is entirely cog-contained, meaning that it does not need hub RAM for code or variables, and that it will only respond to remote commands.

After the launching method returns Spin code may immediately set up another PeekPoke instance. (A PeekPoke Spin object doesn't represent a PeekPoke instance, it is simply a tool for launching PeekPoke instances.) All eight cogs may be running PeekPoke instances using the same pins as long as each is given a unique address.

Some setup methods must be called in a particular order. Specifically,
- `setBaudrate` must come before `setInterbyteTimeoutInMS`, `setInterbyteTimeoutInBitPeriods`, and `setRecoveryTimeInBitPeriods`,
- if either `setRecoveryTimeInMS` or `setRecoveryTimeInBitPeriods` are called then `setBreakThresholdInMS` must be called, even if the threshold has not changed.

The default settings are located in the "Default Settings" and "PeekPoke Default Settings" sections in the CON block of `PeekPoke.spin`. The default settings are:
- baudrate: 115200 bps @ 80 MHz,
- rx pin: 31,
- tx pin: 30,
- interbyte timeout: 1 ms,
- recovery time: 16 bit periods,
- break threshold: 150 ms,
- address: 1,
- port: 112,
- remote writes: enabled,
- remote baud changes: enabled,
- payload code execution: disabled,
- break detection: enabled,
- read range: 0x0000 to 0xffff,
- write range: 0x0000 to 0xffff,
- identifier: 0.

##  <a id="toc">Spin Methods Table</a>
Setup Methods: Serial Settings
- [`setPins(rxPin, txPin)`](#set-pins)
- [`setBaudrate(baudrate)`](#set-baudrate)
- [`setInterbyteTimeoutInMS(milliseconds)`](#set-interbyte-timeout)
- [`setInterbyteTimeoutInBitPeriods(count)`](#set-interbyte-timeout)
- [`setRecoveryTimeInMS(milliseconds)`](#set-recovery-time)
- [`setRecoveryTimeInBitPeriods(count)`](#set-recovery-time)
- [`setBreakThresholdInMS(milliseconds)`](#set-break-threshold)

Setup Methods: Protocol Settings
- [`setAddress(address)`](#set-address)
- [`setPort(port)`](#set-port)

Setup Methods: Enable/Disable Options
- [`enableWriteHub`](#option-write-hub)
- [`disableWriteHub`](#option-write-hub)
- [`enableSetSerialTimings`](#option-set-serial-timings)
- [`disableSetSerialTimings`](#option-set-serial-timings)
- [`enablePayloadExec`](#option-payload-exec)
- [`disablePayloadExec`](#option-payload-exec)
- [`enableBreakDetection`](#option-break-detection)
- [`disableBreakDetection`](#option-break-detection)

Setup Methods: Memory Access Ranges
- [`setReadRange(minAddr, maxAddr)`](#set-read-range)
- [`setWriteRange(minAddr, maxAddr)`](#set-write-range)

Setup Methods: Miscellaneous
- [`setIdentifier(identifier)`](#set-identifier)

Launching Methods
- [`new(par)`](#new)
- [`init(cogID, par)`](#init)

---
## Setup Methods: Serial Settings

#### [^](#toc) - <a id="set-pins">`setPins(rxPin, txPin)`</a>
Sets the serial pins. The two pins may be identical -- the transmit pin is made an output only when sending.

Multiple PeekPoke instances may share the same pin numbers as long as they have unique addresses.

The defaults are pin 31 for receiving and pin 30 for transmitting.

---
#### [^](#toc) - <a id="set-baudrate">`setBaudrate(baudrate)`</a>
Sets the baudrate. Calling this method will be required if the actual system clock frequency is different than what is assumed in `PeekPoke.spin` (currently 80 MHz).

The default is 115200 bps at 80 MHz.

---
#### [^](#toc) - <a id="set-interbyte-timeout">`setInterbyteTimeoutInMS(milliseconds)`, `setInterbyteTimeoutInBitPeriods(count)`</a>
The interbyte timeout is the maximum amount of time that may elapse between command bytes before the command is considered invalid.

Calling either of these methods must follow calling `setBaudrate`.

The default is 1 ms.

---
#### [^](#toc) - <a id="set-recovery-time">`setRecoveryTimeInMS(milliseconds)`, `setRecoveryTimeInBitPeriods(count)`</a>
After a framing error and some parsing errors the PeekPoke instance will enter _recovery mode_. In recovery mode the instance waits for the receive pin to be idle for a certain period of time before it will attempt to listen for another command.

The recovery time should be greater than a byte period.

Calling `setRecoveryTimeInBitPeriods` must follow calling `setBaudrate`.

If either of these methods is called then `setBreakThresholdInMS` must be called, even if the break threshold has not changed.

The default recovery time is 16 bit periods.

---
#### [^](#toc) - <a id="set-break-threshold">`setBreakThresholdInMS(milliseconds)`</a>
The break threshold is the _minimum_ amount of time that the receive pin must be low before the PeekPoke instance will detect a break condition. In practice, the computer should send a break longer than the instance's threshold. Adding 50% -- or even doubling the threshold time -- should ensure reliable detection.

This method must be called after `setRecoveryTimeInBitPeriods` or `setRecoveryTimeInMS` if either of those methods is called, even if the break threshold has not changed.

The default break threshold is 150 ms.

---
## Setup Methods: Protocol Settings

#### [^](#toc) - <a id="set-address">`setAddress(address)`</a>
The address is a number used by the low-level serial protocol to identify each device on the serial line.  There may be up to 31 devices, numbered 1 to 31. Multiple PeekPoke instances may be running in separate cogs and sharing the same pins as long as each is given a unique address.

The default address is 1.

---
#### [^](#toc) - <a id="set-port">`setPort(port)`</a>
The port is a one-byte number used by the low-level serial protocol. Port 0 is reserved for admin commands, but ports 1 to 255 are available for the PeekPoke instance. Instances using different addresses do not need to use different ports.

The default port is 112.

---
## Setup Methods: Enable/Disable Options

#### [^](#toc) - <a id="option-write-hub">`enableWriteHub`, `disableWriteHub`</a>
These methods determine whether remote hub writes will be allowed. Write requests must still be within the allowed range, if enabled.

Remote writes are enabled by default.

---
#### [^](#toc) - <a id="option-set-serial-timings">`enableSetSerialTimings`, `disableSetSerialTimings`</a>
These methods determine whether remote changes to the serial timings (i.e. baudrate switching) will be allowed.

Remote baudrate switching is allowed by default.

---
#### [^](#toc) - <a id="option-payload-exec">`enablePayloadExec`, `disablePayloadExec`</a>
These methods determine whether the PeekPoke instance will allow execution of arbitrary code sent in a payload.

Remote code execution is disabled by default.

---
#### [^](#toc) - <a id="option-break-detection">`enableBreakDetection`, `disableBreakDetection`</a>
These methods determine whether the PeekPoke instance will detect break conditions.

A break condition is interpreted as a command to reset the serial timings to the last known good values (i.e. baudrate reversion).

Remote baudrate reversion is allowed by default.

---
## Setup Methods: Memory Access Ranges

#### [^](#toc) - <a id="set-read-range">`setReadRange(minAddr, maxAddr)`</a>
Defines the allowed range (inclusive) for hub reads. Read requests completely contained in the range [`minAddr`, `maxAddr`] will be allowed, otherwise an `AccessError` exception is raised.

`minAddr` must be less than or equal to `maxAddr`, and both must be in the range [0, 0xffff].

The default read range is [0, 0xffff].

---
#### [^](#toc) - <a id="set-write-range">`setWriteRange(minAddr, maxAddr)`</a>
Defines the allowed range (inclusive) for hub writes. Write requests completely contained in the range  [`minAddr`, `maxAddr`] will be allowed -- any attempted write outside this range will result in an `AccessError` exception being raised before any byte is written. In other words, a single write command is all-or-nothing. 

`minAddr` must be less than or equal to `maxAddr`, and both must be in the range [0, 0xffff].

Use [`disableWriteHub`](#option-write-hub) to disable writes completely.

The default write range is [0, 0xffff].

---
## Setup Methods: Miscellaneous

#### [^](#toc) - <a id="set-identifier">`setIdentifier(identifier)`</a>
The identifier is a 32-bit unsigned integer that may be obtained remotely using the `get_identifier` or `get_info` methods. The identifier is constant during the instance's lifetime. It is intended to be an identifying constant for projects built with PeekPoke as a communications layer, but it may be used for any purpose.

The default identifier is 0.

---
## Launching Methods

#### [^](#toc) - <a id="new">`new(par)`</a>
Launches a PeekPoke instance using Spin's `cognew` command and the current settings. The return value is `cognew`'s return value plus one. So 0 indicates failure due to all cogs being in use, and a non-zero value is the new instance's cogID plus one.

This method waits until the new instance is completely loaded before returning, so it is safe to immediately begin setting up another instance.
  
The `par` argument will be passed to the launched instance via the PAR register. Keep in mind that the PAR register is a 16-bit value, where the bottom two bits are always cleared to zero. The value of the PAR register may be obtained remotely using the `get_par` or `get_info` methods.

---
#### [^](#toc) - <a id="init">`init(cogID, par)`</a>
Launches a PeekPoke instance using Spin's `coginit` command and the current settings. The `coginit` command always succeeds (it will terminate whatever program was running in the given cog).

This method waits until the new instance is completely loaded before returning, so it is safe to immediately begin setting up another instance.
  
The `par` argument will be passed to the launched instance via the PAR register. Keep in mind that the PAR register is a 16-bit value, where the bottom two bits are always cleared to zero. The value of the PAR register may be obtained remotely using the `get_par` or `get_info` methods.
