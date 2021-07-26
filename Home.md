## Satori Generators
Satori Generators is a set of Max abstractions and snippets for composition and performance. Not a set of Max for Live devices.

### Some general principles
* Attempts to conform to size standards set forth by AudioMix blocks
* Even though some modules generate control voltages, does not conform to the 1v/oct standard used by Beap modules. Instead, uses the standard -1.0 to 1.0 range of digital audio amplitudes. 
* Any type of message is allowed on input or output (lists, floats, signal, mc signal)
* Satori Generators is part of a support system for my own personal Risset research, so many modules are phasor-driven or focused on processing the output of a phasor. 

### Requirements
* AudioMix blocks package (available via package manager)
* HIN package (available here on github/stretta)

### Installation
Install in /Max  8/Packages