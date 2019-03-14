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

---

BTN_SELECT = SHARE

BTN_START = OPTIONS

BTN_MODE = playstation button

---

BTN_THUMBL = left stick button

ABS_X = Left Stick X

ABS_Y = left stick Y

---

BTN_THUMBR = right stick button

ABS_RX = right stick X

ABS_RY = right stick Y

---

BTN_TL = L1

BTN_TL2 = L2

ABS_Z = L2 axis

---

BTN_TR = R1

BTN_TR2 = R2

ABS_RZ = R2 axis

---

ABS_HAT0X = hat right 1

ABS_HAT0Y = hat down 1

ABS_HAT0X = hat left -1

ABS_HAT0Y = hat up -1

---

BTN_EAST = circle

BTN_SOUTH = x

BTN_WEST = square

BTN_NORTH = triangle

---

#### state.inputs.get_gamepad() INPUT VALUE

the state is the value of the input that changed

##### ev_type Key

0 = not pressed

1 = pressed

##### ev_type Absolute

0 to 255 range for axis