# Input Events

You can read the input of a player's controller in a unified way across all platforms by using Udon Input Events. These events will work correctly even when the player has remapped their controls. 

There are currently two types of events - [Button](#button-events) and [Axis](#axis-events), which include boolean and float values. Each event also holds a special [UdonInputEventArgs](#udoninputeventargs) object. You can also use [Unity input methods and properties](/worlds/udon/input-events#unity-input-methods-and-properties) to directly read input data. 

## Button Events
Button events include a *bool* value which is **true** when the button is pressed and **false** when it is released. 

### InputJump
Spacebar on Desktop, typically a face button on controllers.

### InputUse
Left-Click on Desktop, typically a trigger button on controllers.

### InputGrab
Left-Click on Desktop, typically a grip button on VR controllers.

### InputDrop
Right-Click on Desktop, press grip button on Vive Wands and some Windows Mixed Reality Controllers, release grip button on others.

## Axis Events
Axis events have a **float** value which typically ranges between -1 and 1. When using a controller with analog sticks, a new event will be triggered for each change in value, from 0 to 0.1, then to 0.2, etc. Desktop users usually output -1, 0, or 1. When a player holds two movement keys at once, such as W and D, the values can be fractions instead.

### InputMoveHorizontal
A and D on Desktop, typically the left stick/pad moving left and right on controllers.

### InputMoveVertical
W and S on Desktop, typically the left stick/pad moving up and down on controllers.

### InputLookVertical
Moving the mouse up and down on Desktop, typically the right stick up and down on gamepad and VR controllers.

### InputLookHorizontal
Moving the mouse left and right on Desktop, turning left and right using the right stick/pad without Comfort Turning on VR controllers, typically the right stick left and right on gamepad controllers.

## UdonInputEventArgs
This object is included in every input event, and holds additional data for the event which may be useful. We may add more data into this object in the future, let us know if you think of something handy you'd like to reference here. For now, it includes:

- **UdonInputEventType**: BUTTON or AXIS
- **boolValue**: True/False if this is a button event, false if it's an axis event (default value)
- **floatValue**: Number between -1 and 1 for an axis event, 0 if it's a button event (default value)
- **handType**: LEFT or RIGHT. Included for keyboard and mouse users as well (mouse is RIGHT, keyboard is LEFT).

## OnInputMethodChanged
This event fires whenever a user switches input methods, like from Keyboard to Mouse, Controller, or Touchscreen. It includes a [VRCInputMethod](/worlds/udon/graph/type-nodes/#vrcsdkbasevrcinputmethod) enum as its parameter.

:::note

The majority of VR controllers used on PC show as `SteamVR2`. However, it is still possible for a user to change to a different input type throughout the session. For example, switching to Quest/Pico hand tracking changes the input method to `Embodied`.

:::

:::note Ambiguous Vive input names 

- `VRCInputMethod.Vive` is a Vive controller running through SteamVR.
- `VRCInputMethod.ViveXr` is a Vive XR Elite Controller running via OpenXR.

:::

## InputManager

`static class VRC.SDKBase.InputManager`

`InputManager` lets you check how the local player is currently interacting with your world.

| Name | Returns | Summary |
| --- | --- | --- |
| IsUsingHandController() | bool | Whether the local player is using VR hand controllers. |
| GetLastUsedInputMethod() | [VRCInputMethod](/worlds/udon/graph/type-nodes/#vrcsdkbasevrcinputmethod) | The input method the local player used most recently. |
| EnableObjectHighlight(GameObject obj, bool enable) | void | Turns the interaction highlight on or off for the `Renderer` on this GameObject. Does not affect renderers on child objects. |
| EnableObjectHighlight(Renderer renderer, bool enable) | void | Turns the interaction highlight on or off for a specific `Renderer`. |

**Example**
```cs
using UdonSharp;
using UnityEngine;
using VRC.SDKBase;

public class HighlightWhenVR : UdonSharpBehaviour
{
    public Renderer targetRenderer;

    void Start()
    {
        InputManager.EnableObjectHighlight(targetRenderer, InputManager.IsUsingHandController());
    }
}
```

:::note

`GetLastUsedInputMethod` reports the last method the player *used*, not the hardware they have connected. A VR player who picks up a keyboard reports `Keyboard` until they use their controllers again. To react to changes as they happen, use [OnInputMethodChanged](#oninputmethodchanged) instead of polling.

:::

## Unity Input Methods and Properties

Udon can access some methods and properties from the [`UnityEngine.Input`](https://docs.unity3d.com/ScriptReference/Input.html) namespace. They provide detailed information about user input.

The following methods and properties are available in Udon: 
- [`Input.anyKey`](https://docs.unity3d.com/ScriptReference/Input-anyKey.html), [`Input.anyKeyDown`](https://docs.unity3d.com/ScriptReference/Input-anyKeyDown.html)
- [`Input.inputString`](https://docs.unity3d.com/ScriptReference/Input-inputString.html)
- [`Input.imeIsSelected`](https://docs.unity3d.com/ScriptReference/Input-imeIsSelected.html)
- [`Input.GetAxis()`](https://docs.unity3d.com/ScriptReference/Input.GetAxis.html), [`Input.GetAxisRaw()`](https://docs.unity3d.com/ScriptReference/Input.GetAxisRaw.html)
- [`Input.GetButton()`](https://docs.unity3d.com/ScriptReference/Input.GetButton.html), [`Input.GetButtonDown()`](https://docs.unity3d.com/ScriptReference/Input.GetButtonDown.html), [`Input.GetButtonUp()`](https://docs.unity3d.com/ScriptReference/Input.GetButtonUp.html)
- [`Input.GetMouseButton()`](https://docs.unity3d.com/ScriptReference/Input.GetMouseButton.html), [`Input.GetMouseButtonDown()`](https://docs.unity3d.com/ScriptReference/Input.GetMouseButtonDown.html), [`Input.GetMouseButtonUp()`](https://docs.unity3d.com/ScriptReference/Input.GetMouseButtonUp.html)
- [`Input.GetJoystickNames()`](https://docs.unity3d.com/ScriptReference/Input.GetJoystickNames.html)
- [`Input.GetKey()`](https://docs.unity3d.com/ScriptReference/Input.GetKey.html), [`Input.GetKeyUp()`](https://docs.unity3d.com/ScriptReference/Input.GetKeyUp.html), [`Input.GetKeyDown()`](https://docs.unity3d.com/ScriptReference/Input.GetKeyDown.html)

## Input Detection in VRChat Menus

Udon can't detect input while any of the following VRChat menus are open:
- Main menu
- Quick menu (Desktop or mobile only)
- Text input popup

When you open a VRChat menu, Udon releases all held inputs, even if you continue holding them. For example:
- If you hold the arrow key and open the VRChat menu, `Input.GetButtonUp()` returns `true` for that key.
- If you hold the jump button and open the VRChat menu, Udon executes `InputJump(false)`.

When you close a VRChat menu, Udon presses all held **Unity** inputs. For example:
- If you hold the right arrow key while closing the VRChat menu, `Input.GetButtonDown()` returns `true` for that key.
- If you hold the jump button and close the VRChat menu, Udon does **not** execute `InputJump(true)`.
