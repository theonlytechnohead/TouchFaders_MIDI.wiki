### The basics
I'm assuming you know about MIDI, how it works, and you've looked at the Parameter Changelist spreadsheet for the console.  
If not, see [[MIDI basics|MIDI-basics]] first, and read all the way down to the [[SysEx format|MIDI-basics#How-does-the-SysEx-format-work]]

### Prerequisite info
Decoding the MIDI data from the console can sometimes be tricky in practice.  
This page is here to provide working examples in C#, although this can be easily ported to C, C++, Java, and more with some effort.  
There are some conventions that I will assume:
* All values will be in hexadecimal format (0-9, A-F)
* I will be focusing on what to do with the actual data bytes, not how to get them or manage the MIDI connection, etc.
* Given the MIDI SysEx format of `{ 43, 1n, 3E, 12, cc, eh, el, ih, il, ch, cl, dd, dd, dd, dd, dd, F7 }`, I will refer to the data bytes `dd` as data1 through data5 where applicable

## How to convert an MSB and LSB to a single value
i.e. how do you get the actual channel number from `ch` and `cl`?  
This also applies to any value with a `HIGH` and a `LOW` byte (also called the <ins>**M**ost **S**ignificant **B**it</ins> and <ins>**L**east **S**ignificant **B**it</ins>)

```cs
byte channelMSB = bytes[9];                  // channel number MSB
byte channelLSB = bytes[10];                 // channel number LSB
ushort channel = (ushort)(channelMSB << 7);  // Convert MSB to ushort in the right place
channel += channelLSB;                       // Add LSB
```
In the above code, you need to convert the MSB `byte` to something with *at least* 14 bits. `ushort` has 16 bits, and suits this very well.  
Once the MSB is a `ushort`, shift it to the left by **7** bits.  
Now, you can safely add the LSB to your new `ushort` to get the final value, as a `ushort`. You might need to do some more explicit casting, depending on what language you are using.  
At this point, `channel` is the 0-indexed channel for the mixer, e.g. `CH 1` is at index **0**.

## How to convert a fader value to a number
or, how do you get from `00 00 00 06 37` to `0dB`?  
You don't, not very easily.  
Otherwise, to get from `06 37` to `823`:  

To get from the fader value to an integer between 0 and 1023 (the full range of any fader on the console), you can simply use the last byte as the LSB, and the next byte to the left as the MSB, applied to [this code](#How-to-convert-an-MSB-and-LSB-to-a-single-value).
After that, it's up to you to use the tables provided in the Parameter Changelist spreadsheet to look up the appropriate decibel values for the fader you're adjusting.