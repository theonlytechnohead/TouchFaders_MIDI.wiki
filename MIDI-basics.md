I'm trying not to assume that you know *anything* about MIDI et al., so this section is here to help you get started.
### What is MIDI?
The <ins>**M**usical **I**nstrument **D**igital **I**nterface</ins> has been around since the early 1980s.  
It is capable of transmitting 2,500 bytes per second, and is directional (separate cables are required for input and ouput).  
![](https://github.com/theonlytechnohead/TouchFaders_MIDI/blob/master/MIDI_ports.png)
*Pictured: The control I/O ports on an LS9 console, including the <ins>MIDI in</ins> and <ins>MIDI out</ins> ports*  
MIDI allows musical instruments to communicate with each other, and even tigger or control each other.  
Before we get to a MIDI message, we first need to understand...

### Bits and bytes
MIDI uses binary to transmit data, which consists of 1's and 0's (henceforth called 'bits' **bi**nary digi**ts**).  
To count to more than 1 in binary, we can consider a *sequence* bits. In the 1980s, a standard representation of binary numbering was still being developed, thus MIDI took the liberty of creating a somewhat unique system.  
You've probably heard of the term 'byte' used to represent a sequence of 8 bits. For MIDI, it does in fact transmit data in 8-bit sequences (with 1 extra bit at the start and end of transmission).  
However, MIDI is special, in that the uppermost bit **is not** used for counting numbers, but instead signifies a '<ins>status byte</ins>.'  
Thus, MIDI can count from 0-127 in a single byte.

*MIDI protocol format, in bits:*
| start bit | status bit | data (7 bits) | end bit |
| :---: | :---: | :---: | :---: |
| `0` | `1` | `0 0 0 0 0 0 0` | `0` |

#### Bytes
Now that we know how *one* byte is transmitted, we can forget about it completely, because you'll (hopefully) never have to actually worry about that level of detail.  
We'll just assume that a `byte` contains a value from 0-127, and can be magically communicated by MIDI.  
MIDI transmits various types of messages, the simplest being a collection of 3 bytes: one status, and two data.  
For example, the MIDI 'Note on' message for turning on middle-C with moderate velocity is: `92 3C 64`  
| byte | details |
| :---: | :--- |
| `92` | Note on `90` on channel 3 `2` |
|`3C` | decimal 60, typically middle-C |
| `64`| velocity set to decimal 100, which is 100/127 = ~80% (how hard the note/key is hit) |

One thing to note: some MIDI commands specify a 'channel.' This allows for multiple MIDI devices to be connected together, yet still control them separately, by using the channels to separate commands.  
Other MIDI commands don't have a channel, and all devices will thus react to them.  

Now that you've heard about MIDI commands several times, and you understand how MIDI works, the following table should make some sense.  
*`n` is 0-15, specifying the MIDI 'channel' to be used*
### MIDI command table
| status byte | detail | data bytes | data byte 1 | data byte 2+ |
| :---: | :---: | :---: | :---: | :---: |
| `8n` | Note off | 2 | pitch (note) | velocity |
| `9n` | Note on | 2 | pitch (note) | velocity |
| `An` | Key pressure | 2 | key (note) | pressure |
| `Bn` | Control change | 2 | control | value|
| `Cn` | Program change | 1 | program |
| `Dn` | Channel pressure | 1 | pressure |
| `En` | Pitch bend | 2 | bend LSB | bend MSB |
| `Fx` | **System common** | | **these messages don't** | **have a channel** |
| `F0` | Start system exclusive | *1+* | manufacturer ID | *manufacturer-specified* |
| `F1` | *Reserved* |
| `F2` | Playback position | 2 | position LSB | position MSB |
| `F3` | Playback select | 1 | song number |
| `F4` | *Reserved* |
| `F5` | *Unofficial bus select* | 1 | *bus number* |
| `F6` | Tune request | 0 |
| `F7` | End system exclusive | 0 |
| `F8` | Playback timing (tick) | 0 |
| `FA` | Start playback | 0 |
| `FB` | Continue playback | 0 |
| `FC` | Stop playback | 0 |
| `FE` | Active sensing | 0 |
| `FF` | System reset | 0 |

### What is a System Exclusive (SysEx) message?
A SysEx message has no pre-determined length. They exist to allow manufacturers to send arbitrary bytes back-and-forth, over MIDI.  
In the case of the LS9, YAMAHA® has added about **300** more commands to control the console!  
A system exclusive message has three parts to it:
| start byte | data bytes | end byte |
| :---: | :---: | :---: |
| `F0` | `00 01 02 03 04 ...` | `F7` |

Each of these data bytes, just like normal MIDI, can hold a value from 0-127.  
This also allows for some cleverness, as regular MIDI commands can be added in the middle of a SysEx message! For example, if a key is pressed while transmitting a SysEx message, the status byte for Note on would stand out from the SysEx data bytes, and the receiver would interpret the following two bytes as usual for a Note on command, before resuming receipt of the SysEx transmission.  
In practise, you don't have to worry about that (I think it's really neat)  
Now we can look at how YAMAHA® uses MIDI's SysEx to control the LS9 (and other) consoles...

### How does the SysEx format work?
As an example, let's look at kInputOn -> kChannelOn:  
`{F0, 43, 1n, 3E, 12, 01, 00, 31, 00, 00, cc, cc, dd, dd, dd, dd, dd, F7}` *(from the parameter changelist spreadsheet)*  
| byte | details |
| :---: | :--- |
| `F0` | Start SysEx |
| `43` | YAMAHA®s ID |
| `1n` | `1` is receiving/setting, `n` specifies the device ID (0-15) |
| `3E` | Digital mixer |
| `12` | LS9 |
| `01` | Data category |
| `00` | Element number, high **'kInputOn'** |
| `31` | Element number, low **'kInputOn'** |
| `00` | Index number, high **'kChannelOn'** |
| `00` | Index number, low **'kChannelOn'** |
| `cc` | Channel index, high |
| `cc` | Channel index, low |
| `dd` | Data MSB ... |
| `dd` | ... data ... |
| `dd` | ... data ... |
| `dd` | ... data ... |
| `dd` | ... data LSB **1 for on, 0 for off** |
| `F7` | End SysEx |

#### Requesting
The other half of this format is the *request* side of things, which is nearly identical to above, except for:  
`1n` becomes `3n` - When the console receives a 3 here, it will retransmit the required value, with a `1n`  
There are no data bytes.  

The parameter changelist spreadsheet shows the request message for all commands as well.

---
Written with information from [David's MIDI Spec](https://www.cs.cmu.edu/~music/cmsip/readings/davids-midi-spec.htm) and [MIDO readthedocs.io](https://mido.readthedocs.io/en/latest/about_midi.html)

"Yamaha" is a registered trademark of Yamaha Corporation.