this is the library being used for reading input from my dualshock 4

## Links

https://inputs.readthedocs.io/en/latest/

https://github.com/zeth/inputs

## get_gamepad() notes

#### ev_type.inputs.get_gamepad() TYPE

the ev_type is the type of info received from the gamepad

Sync = idk what this is I ignore it

Misc = idk I ignore this too

Key = a button was pressed

Absolute = change in axis values

#### code.inputs.get_gamepad() INPUT NAME

the code is the name of the value that changed

ABS_X - Left Stick X

ABS_Z - Left Trigger axis

ABS_RZ - Right Trigger axis

#### state.inputs.get_gamepad() INPUT VALUE

the state is the value of the input that changed

##### ev_type Key

0 = not pressed

1 = pressed

##### ev_type Absolute

0 to 255 range for axis