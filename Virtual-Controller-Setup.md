# IN PROGRESS

# XBox Controller Setup
## Setup Ping Pong ball

## Open of USB controller tool

## Verify Controller

# Virtual Controller Setup
1. Set "gamepad_api_enabled" to "true" in `%appdata%\PSMoveService\DeviceManagerConfig.json`
1. Set "virtual_controller_count" to "1" in `%appdata%\PSMoveService\ControllerManagerConfig.json`
1. Launch and then shutdown PSMoveService. This will create `%appdata%\PSMoveService\VirtualController_0.json`
1. Open `VirtualController_0.json` and set the "bulb_radius" to the appropriate size
    * 2cm for a regulation ping pong ball
1. Relaunch PSMoveService and then open PSMOveConfigTool
1. You should see a new VirtualController Entry
1. Assign a gamepad index
1. Test the buttons in the "Test Buttons" window
1. Select the next gamepad index if the buttons don't work 

XBox 360 controller button mappings
button0 - DPad Up
button1 - DPad Down
button2 - DPad Left
button3 - DPad Right
button4 - Start
button5 - Back
button6 - Left Thumbstick Click
button7 - Right Thumbstick Click
button8 - Left Bumper
button9 - Right Bumper
button10 - A
button11 - B
button12 - X
button13 - Y                    
button14 - Jewel

Axis0 - Left Thumbstick X [-1,1]
Axis1 - Left Thumbstick Y [-1,1]
Axis2 - Right Thumbstick X [-1,1]
Axis3 - Right Thumbstick Y [-1,1]
Axis4 - Left Trigger [-1,1]
Axis5 - Right Trigger [-1,1]

```
    "virtual_button" : {
        "gamepad_button_4":"system",
        "gamepad_button_13":"application_menu",
        "gamepad_button_8":"grip",
        "gamepad_button_9":"grip",
        "gamepad_button_2":"dpad_left",
        "gamepad_button_0":"dpad_up",
        "gamepad_button_3":"dpad_right",
        "gamepad_button_1":"dpad_down",
        "gamepad_button_10":"a",
        "gamepad_button_6":"touchpad",
        "gamepad_button_7":"touchpad"
    },
    "virtual_axis" : {
        "trigger_axis_index" : 5,
        "touchpad_x_axis_index" : 2,
        "touchpad_y_axis_index" : 3
    },
    "virtual_controller" : {
        "hmd_align_button" : "gamepad_button_5",
        "override_model" : "generic_controller"
    },
    "virtual_controller_ik" : {
        "enable_ik" : true,
        "first_hand": "right",
        "second_hand": "left",
        "neck_length" : 0.2f,
        "half_shoulder_length" : 0.22,
        "upper_arm_length" : 0.3,
        "lower_arm_length" : 0.35
    }
```