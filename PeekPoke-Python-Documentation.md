This page contains the **Python** documentation for the PeekPoke project.

Links:
- Spin Documentation: https://github.com/chris-siedell/PeekPoke/wiki/PeekPoke-Spin-Documentation/
- Source (has spin file): https://github.com/chris-siedell/PeekPoke
- pip command: `pip install peekpoke` or `pip3 install peekpoke`
- On PyPI: https://pypi.org/project/peekpoke/
- Project Homepage: http://siedell.com/projects/PeekPoke/

## Example
```python
from peekpoke import PeekPoke

# Assuming a PeekPoke instance is running on the serial port...
p = PeekPoke(ser_port)
p.get_int(0, 4)                      # returns 80000000, if that is Spin's clkfreq
p.get_str(65297, 30)                 # returns 'Copyright 2005  Parallax, Inc.'
p.get_ints(0xe000, 2, 4)             # returns [0, 50, 101, 151], from sine table

# Assuming the address of a write-safe buffer of 20 bytes was passed as PAR...
addr = p.get_par()                   # returns the PAR register
p.fill_bytes(addr, 20, b'-')
p.set_bytes(addr, b'Cat')
p.get_bytes(addr, 20)                # returns bytearray(b'Cat-----------------')
p.set_str(addr, 20, 'Hello')
p.get_str(addr, 20)                  # returns 'Hello'
p.set_int(addr, 2, 2018)
p.get_int(addr, 2)                   # returns 2018
p.set_ints(addr, 4, [0, -1, 2000000000], signed=True)
p.get_ints(addr, 4, 3, signed=True)  # returns [0, -1, 2000000000]

# The following may be necessary when reloading the Propeller...
from crow.host import Host
Host.close(ser_port)                 # closes the serial port
Host.open(ser_port)                  # re-opens the serial port
```

## <a id="toc">Table of Contents

Class Properties
- [`VERSION`](#version)

Creating
- [`PeekPoke(serial_port_name)`](#creating)

Properties
- [`serial_port_name`](#serial-port-name)
- [`address`](#address)
- [`port`](#port)
- [`baudrate`](#baudrate)

Hub Memory: Binary Data Methods
- [`get_bytes(hub_address, count)`](#get-bytes)
- [`set_bytes(hub_address, data)`](#set-bytes)
- [`fill_bytes(hub_address, num_bytes, pattern)`](#fill-bytes)

Hub Memory: String Methods
- [`get_str(hub_address, max_bytes)`](#get-str)
- [`set_str(hub_address, max_bytes, string)`](#set-str)

Hub Memory: Integer Methods
- [`get_int(hub_address, length)`](#get-int)
- [`set_int(hub_address, length, integer)`](#set-int)
- [`get_ints(hub_address, length, count)`](#get-ints)
- [`set_ints(hub_address, length, integers)`](#set-ints)

Baudrate Methods
- [`switch_baudrate(baudrate)`](#switch-baudrate)
- [`revert_baudrate()`](#revert-baudrate)

Token Methods
- [`get_token()`](#get-token)
- [`set_token(token)`](#set-token)
- [`get_token_bytes()`](#get-token-bytes)
- [`set_token_bytes(token)`](#set-token-bytes)

Miscellaneous Methods
- [`get_par()`](#get-par)
- [`get_identifier()`](#get-identifier)
- [`get_info()`](#get-info)
- [`estimate_clkfreq()`](#estimate-clkfreq)


---
## Class Properties

### [^](#toc) - <a id="version">`VERSION`</a>
The version string for the PeekPoke Python package. Compare it to the version on PyPI (<https://pypi.org/project/peekpoke/>) to see if the package is up-to-date.

---
## Creating

#### [^](#toc) - <a id="creating">`PeekPoke(serial_port_name, address=1, port=112)`</a>
The new PeekPoke object requires the name of the serial port to use.

Communication with a PeekPoke instance also requires address and port numbers (these are used by the low-level serial protocol). Address 1 and port 112 are the defaults used by PeekPoke. These properties may be changed after object creation.

---
## Properties

#### [^](#toc) - <a id="serial-port-name">`serial_port_name`</a>
This property selects the serial port used by the PeekPoke object.

Sometimes it may be necessary to momentarily close the serial port. This may be required if reloading code to the Propeller, for example. Closing and re-opening the serial port can be done with this code:

```python
from crow.host import Host
Host.close(serial_port_name)
Host.open(serial_port_name)
```

---
#### [^](#toc) - <a id="address">`address`</a>
The serial protocol address used by the PeekPoke instance. Defaults to 1.

The Crow protocol, which is used for low-level serial communications,  allows for addresses 1 to 31.

---
#### [^](#toc) - <a id="port">`port`</a>
The serial protocol port number used by the PeekPoke service. Defaults to 112.

The Crow protocol, which is used for low-level serial communications, allows for ports 0 to 255. Port 0 is used by the CrowAdmin service.

---
#### [^](#toc) - <a id="baudrate">`baudrate`</a>
The baudrate used by the computer. Defaults to 115200 bps.

---
## Hub Memory: Binary Data Methods

#### [^](#toc) - <a id="get-bytes">`get_bytes(hub_address, count, *, atomic=False)`</a>
Reads `count` bytes of hub memory starting at `hub_address` and returns the data as a bytearray.

The `atomic` option, if `True`, will result in the method raising a `ValueError` exception if more than one low-level serial transaction is required. Individual serial transactions may be considered atomic since the command packet is completely received into a buffer and checked for errors before performing the command. The size limits of atomic hub reads and writes may vary between different PeekPoke implementations. The limits for a given instance can be obtained using the [`get_info`](#get-info) method.

This method will raise `peekpoke.AccessError` if any part of the request is outside the allowed reading range.

---
#### [^](#toc) - <a id="set-bytes">`set_bytes(hub_address, data, *, atomic=False)`</a>
Writes `data` to hub memory starting at `hub_address`. `data` should be a bytes-like object.

See [get_bytes](#get-bytes) for an explanation of the `atomic` argument.

This method will raise `peekpoke.AccessError` if any part of the request is outside the allowed writing range.

---
#### [^](#toc) - <a id="fill-bytes">`fill_bytes(hub_address, num_bytes, pattern, *, atomic=False)`</a>
Fills a block of hub memory with continuous repeats of the given pattern. `pattern` should be a bytes-like object.

See [get_bytes](#get-bytes) for an explanation of the `atomic` argument.

This method will raise `peekpoke.AccessError` if any part of the request is outside the allowed writing range.

---
## Hub Memory: String Methods

#### [^](#toc) - <a id="get-str">`get_str(hub_address, max_bytes, *, encoding='latin_1', errors='replace', nul_terminated=True, atomic=False)`</a>
Reads bytes from hub memory and returns them as a string.

`max_bytes` is the maximum amount of memory to scan for the string. If `nul_terminated` is `True` reading stops after the first NUL byte (0x00), otherwise it continues until `max_bytes` have been read.

The `encoding` and `errors` arguments control how the bytes are decoded into a string (see <https://docs.python.org/3/library/stdtypes.html#bytes.decode> for details).

See [get_bytes](#get-bytes) for an explanation of the `atomic` argument.

This method will raise `peekpoke.AccessError` if any part of the request is outside the allowed reading range.

---
#### [^](#toc) - <a id="set-str">`set_str(hub_address, max_bytes, string, *, encoding='latin_1', errors='replace', nul_terminated=True, truncate=False, atomic=False)`</a>
Converts a string into bytes and writes them to hub memory.

`max_bytes` is the maximum amount of memory that may be used by the string, including the optional terminating NUL. Only the number of bytes actually required by the encoded string will be written.

A NUL (0x00) is appended to the encoded string if `nul_terminated` is `True`.

If `truncate` is `True` this method will truncate the byte encoding to `max_bytes` if necessary. Otherwise, a `ValueError` is raised. The last byte of the truncated encoding will always be NUL if `nul_terminated` is `True`. Beware that a simple byte based truncation is used. This type of truncation will be safe for single byte encodings (e.g. 'ascii' and 'latin_1'), but can produce errors with encodings with multiple bytes per glyph (e.g. 'utf_8').

The `encoding` and `errors` arguments control how the string is encoded into bytes (see <https://docs.python.org/3/library/stdtypes.html#str.encode> for details).

See [get_bytes](#get-bytes) for an explanation of the `atomic` argument.

This method will raise `peekpoke.AccessError` if any part of the request is outside the allowed writing range.

---
## Hub Memory: Integer Methods

#### [^](#toc) - <a id="get-int">`get_int(hub_address, length, *, alignment='length', byteorder='little', signed=False)`</a>)

Reads `length` bytes from hub memory and returns them as a integer.

Valid options for `length` are 1, 2, 4, and 8 bytes.

The `alignment` argument provides a safety check that restricts the hub address to certain values. Valid options are `'length'` (the default), `'byte'`, `'word'`, and `'long'`. Word alignment means the hub address must be divisible by two, and long alignment means it must be divisible by four. All hub addresses are byte aligned. A `ValueError` exception is raised if the hub address does not have the correct alignment for the given length.

The `byteorder` and `signed` arguments specify how the bytes are converted into an integer. See <https://docs.python.org/3/library/stdtypes.html#int.from_bytes> for more information.

This method will raise `peekpoke.AccessError` if any part of the request is outside the allowed reading range.

---
#### [^](#toc) - <a id="set-int">`set_int(hub_address, length, integer, *, alignment='length', byteorder='little', signed=False)`</a>)
Writes the given integer to `length` bytes of hub memory.

See [get_int](#get-int) for an explanation of the `length` and `alignment` arguments.

The `byteorder` and `signed` arguments specify how the integer is converted into bytes. See <https://docs.python.org/3/library/stdtypes.html#int.to_bytes> for more information.

This method will raise `peekpoke.AccessError` if any part of the request is outside the allowed writing range.

---
#### [^](#toc) - <a id="get-ints">`get_ints(hub_address, length, count, *, alignment='length', byteorder='little', signed=False, atomic=False)`</a>)
Reads an array of hub memory and returns a list of integers. The array should start at `hub_address` and have `count`*`length` bytes.

See [get_int](#get-int) for an explanation of the `length` and `alignment` arguments.

The `byteorder` and `signed` arguments specify how the bytes are converted into integers. See <https://docs.python.org/3/library/stdtypes.html#int.from_bytes> for more information.

See [get_bytes](#get-bytes) for an explanation of the `atomic` argument.

This method will raise `peekpoke.AccessError` if any part of the request is outside the allowed reading range.

---
#### [^](#toc) - <a id="set-ints">`set_ints(hub_address, length, integers, *, alignment='length', byteorder='little', signed=False, atomic=False)`</a>)
Writes a list of integers to hub memory as an array. The array will start at `hub_address` and take `count`*`length` bytes.

See [get_int](#get-int) for an explanation of the `length` and `alignment` arguments.

The `byteorder` and `signed` arguments specify how the integers are converted into bytes. See <https://docs.python.org/3/library/stdtypes.html#int.to_bytes> for more information.

See [get_bytes](#get-bytes) for an explanation of the `atomic` argument.

This method will raise `peekpoke.AccessError` if any part of the request is outside the allowed writing range.

---
## Baudrate Methods

#### [^](#toc) - <a id="switch-baudrate">`switch_baudrate(baudrate, *, clkfreq=None, use_hub_clkfreq=False)`</a>
Sets both the local and remote baudrates.

The Propeller's clock frequency is required in order to set the baudrate. There are three ways the PeekPoke object can get its value:
- Use the `clkfreq` argument.
- Set the `use_hub_clkfreq` argument to `True`. The first long of hub RAM will be used as the clock frequency (this is where Spin stores its `clkfreq`). This option requires that hub addresses 0 to 3 be in the allowed reading range.
- Let the PeekPoke object estimate the clock frequency given the current baudrate and the Propeller's serial timings. This is the default option. The problem with this option is that it may introduce errors that grow with repeated baudrate switches.

Baudrates as fast as 26 clocks per bit period are allowed. Clocks per bit period is given by `clkfreq`/`baudrate`.

---
#### [^](#toc) - <a id="revert-baudrate">`revert_baudrate()`</a>

Changes the local baudrate back to the last known good value, and sends a break condition to the Propeller to instruct it to do the same.

**Beware**: the break condition will affect all devices on the serial line (i.e. at other addresses), not just the PeekPoke device.

The "last known good value" is defined as the baudrate used for the last successful PeekPoke level serial transaction, so successful CrowAdmin commands do not count.

---
## Token Methods

#### [^](#toc) - <a id="get-token">`get_token(*, byteorder='little', signed=False)`</a>
Returns the token as an integer.

The token is a cog register (four byte value) that may be read and written remotely. It always defaults to 0 on launch. It may be used for session management, or for detecting when the Propeller has rebooted.

The optional `byteorder` and `signed` arguments control how the token is converted to an integer.

---
#### [^](#toc) - <a id="set-token">`set_token(token, *, byteorder='little', signed=False)`</a>
Sets the token given an integer.

The optional `byteorder` and `signed` arguments control how the token is converted into bytes.

---
#### [^](#toc) - <a id="get-token-bytes">`get_token_bytes()`</a>
Returns the token value as a bytes-like object of length four.

---
#### [^](#toc) - <a id="set-token-bytes">`set_token_bytes(token, *, use_padding=True)`</a>
Sets the token given a bytes-like object. `token` must be four bytes or less, unless `use_padding` is `False`, in which case it must be exactly four bytes.

---
## Miscellaneous Methods

#### [^](#toc) - <a id="get-par">`get_par(*, use_cached=True)`</a>
Returns the value of the PAR register, which was set by the code that launched the PeekPoke instance. This value may be used for any purpose, but keep in mind that it is a 16-bit unsigned integer where the bottom two bits are always cleared to zero. (PAR is designed for passing long-aligned hub addresses.)

By default the PeekPoke object will use a cached value. Set `use_cached` to `False` to force the value to be reloaded.

---
#### [^](#toc) - <a id="get-identifier">`get_identifier(*, use_cached=True)`</a>
Returns a constant, 32-bit unsigned integer set by the setup code on the Propeller (the default is 0). It may be used for any purpose, such as identifying the project or build.

By default the PeekPoke object will use a cached value. Set `use_cached` to `False` to force the value to be reloaded.

---
#### [^](#toc) - <a id="get-info">`get_info(*, use_cached=True)`</a>
Returns a PeekPokeInfo object containing information about the remote PeekPoke instance. A PeekPokeInfo object has the following properties:

- `par` - the value of the PAR register, which was set by the user when the instance was launched.
- `identifier` - a constant, unsigned 32-bit integer set by the user.
- `min_read_address` - the lowest hub address that may be read remotely.
- `max_read_address` - the highest hub address that may be read remotely.
- `min_write_address` - the lowest hub address that may be written remotely.
- `max_write_address` - the highest hub address that may be written remotely.
- `max_atomic_read` - the maximum number of bytes that may be read in a single low-level serial transaction.
- `max_atomic_write` - the maximum number of bytes that may be written in a single low-level serial transaction.
- `peekpoke_version` - the version of the PeekPoke protocol that the device is using.
- `available_commands_bitmask` - specifies which low-level serial commands are available.
- `layout_id` - a bytes-like object of length four that identifies the cog layout used by the instance.
- `serial_timings_format` - identifies the format of the serial timings information.

By default the PeekPoke object will use cached information. Set `use_cached` to `False` to force the information to be reloaded.

---
#### [^](#toc) - <a id="estimate-clkfreq">`estimate_clkfreq()`</a>
Returns an estimate of the Propeller's system clock frequency, in Hz. The estimate is based on the current baudrate and the Propeller's serial timings.

---


