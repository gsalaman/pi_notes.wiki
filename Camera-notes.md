Run under full raspbian for window previews.

[raspiconfig to enable camera]

raspistill is the program to take pics.  

`raspistill -f` will do a full screen preview for 5s, then end.  
If you don't get a preview image, chances are your cable isn't connected right...it's finicky.

`raspistill -k` enables keypress mode...keeps preview going until x <enter> pressed.

