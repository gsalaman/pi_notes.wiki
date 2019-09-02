(note...need to confirm this stuff)  
`sudo apt-get install python-pyaudio`

There may be a conflict between the matrix and audio.  I'm using a USB dongle.

To test:    
`lsusb`  
`arecord -l`  
`arecord -D plight:1,0 -d 3 test.wav`  
`aplay test.wav`  