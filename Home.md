# Xmfract, fractal explorer for X11/Motif
## Main issue
This program has been tested on Slackware 14.2 (32 bit Intel) and Ubuntu 18.04 LTS (64 bit Intel). 
It works well on 32 bit, but there are some remaining issues on 64 bit with the program terminating 
after saving an image in gif format. The code is likely to contain incorrect assumptions on pointer size. 
## Other bugs/deficiencies
* The handling of color is a bit defective. Fractals appear as dark blue on X11 screen, but in many colors once 
saved to GIF format. 
* Saved GIF file have colors that are rather pale. 
* Better formats such as PNG are not available for saving images. 