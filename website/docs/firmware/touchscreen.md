---
sidebar_position: 2
title: Touchscreen
---

# Touchscreen

The controller supports the Fire 4.3-inch 480×272 and 5-inch 800×480 RGB capacitive panels and detects which is connected at start-up.

<div className="lcd-gallery">
  <figure>
    <img src={require('@site/static/img/lcd/en/menu.png').default} alt="Main menu" />
    <figcaption>Main menu</figcaption>
  </figure>
  <figure>
    <img src={require('@site/static/img/lcd/en/arm.png').default} alt="Arm and joints" />
    <figcaption>Arm and joints</figcaption>
  </figure>
  <figure>
    <img src={require('@site/static/img/lcd/en/3d-view.png').default} alt="3D view" />
    <figcaption>3D view</figcaption>
  </figure>
  <figure>
    <img src={require('@site/static/img/lcd/en/gravity.png').default} alt="Gravity compensation" />
    <figcaption>Gravity compensation</figcaption>
  </figure>
  <figure>
    <img src={require('@site/static/img/lcd/en/joint-impedance.png').default} alt="Joint impedance" />
    <figcaption>Joint impedance</figcaption>
  </figure>
  <figure>
    <img src={require('@site/static/img/lcd/en/cartesian-impedance.png').default} alt="Cartesian impedance" />
    <figcaption>Cartesian impedance</figcaption>
  </figure>
  <figure>
    <img src={require('@site/static/img/lcd/en/joint-admittance.png').default} alt="Joint admittance" />
    <figcaption>Joint admittance</figcaption>
  </figure>
  <figure>
    <img src={require('@site/static/img/lcd/en/cartesian-admittance.png').default} alt="Cartesian admittance" />
    <figcaption>Cartesian admittance</figcaption>
  </figure>
  <figure>
    <img src={require('@site/static/img/lcd/en/network.png').default} alt="Network settings" />
    <figcaption>Network settings</figcaption>
  </figure>
  <figure>
    <img src={require('@site/static/img/lcd/en/diagnostics.png').default} alt="Diagnostics" />
    <figcaption>Diagnostics</figcaption>
  </figure>
  <figure>
    <img src={require('@site/static/img/lcd/en/language.png').default} alt="Display language" />
    <figcaption>Display language</figcaption>
  </figure>
  <figure>
    <img src={require('@site/static/img/lcd/en/motors.png').default} alt="Motor table" />
    <figcaption>Motor table</figcaption>
  </figure>
  <figure>
    <img src={require('@site/static/img/lcd/en/tool-profile.png').default} alt="Tool profile" />
    <figcaption>Tool profile</figcaption>
  </figure>
  <figure>
    <img src={require('@site/static/img/lcd/en/payload-id.png').default} alt="Payload identification" />
    <figcaption>Payload identification</figcaption>
  </figure>
  <figure>
    <img src={require('@site/static/img/lcd/en/tcp-calibration.png').default} alt="TCP calibration" />
    <figcaption>TCP calibration</figcaption>
  </figure>
</div>

The firmware's UI and 3D renderer generated these screenshots with simulated joint and tool data.

## 4.3-inch layout

- **Main menu** with ten tiles: Arm & Joints, 3D View, Gravity Compensation, Network, Joint Impedance, Cartesian Impedance, Joint Admittance, Cartesian Admittance, Diagnostics and Settings. Each tile shows live status, turns green when its mode is active and orange when something needs attention.
- **The same top bar on every page**: back button, page title, controller state, a health word and **STOP** in the top-right corner.
- **Compliance pages** list the mode's parameters. Select a row and adjust it with the slider. The ENTER button shows the controller's actual state: blue when the mode is off, amber while it is ramping, green when it is active.
- **Settings** selects English or Simplified Chinese for the whole 4.3-inch interface. The choice is saved to the controller's flash only while all drives are disabled.

The 5-inch panel keeps its English, tab-based layout.

## Tool setup

On [firmware 0.3.1](updates.md), open **Settings → Tools** on the 4.3-inch panel or **SETTINGS** on the 5-inch panel. Check the active name before calibrating. Choose **+ New tool** to create a profile, or open **Tool library** to edit a saved one. The controller stores up to eight named tools alongside the bare flange.

:::caution[Automatic motion]
**Start identification** moves the arm through neutral and ten pairs of poses, then back through neutral to joint zero. Check the entire path, including clearance for the tool and cables in the folded pose. The firmware does not check for collisions. STOP cancels the remaining moves, including the return to zero.
:::

- **Payload ID.** Keep the same tool mounted and the gripper opening fixed. The controller uses the bare-arm model during identification and approaches each pose from both directions. Compare the result with the measured tool mass and mounting direction. Rejected fits remain available for inspection.
- **TCP calibration.** Approach one fixed point with four different wrist orientations. Tap a row to record the pose. You can choose up to nine poses, retake individual points and check the result at an independent pose. **TCP axes** lets you keep the flange orientation or teach +Z and optionally +X.
- **Save and use.** Apply a profile while the arm is stationary in IDLE hold or disabled. The change takes effect in RAM. All drives must be disabled for pending changes to reach flash. Wait for the pending message to clear before removing controller power.

In **3D View**, select a saved tool to preview its TCP axes and center of mass. Previewing a tool leaves the active profile unchanged.

With [SDK 0.2.3](../software/sdk.md), call `Tool.read_active()` to check which profile is applied. Use the SDK to edit, save or switch tools. Payload identification and TCP calibration run on the touchscreen.

## Panel keys and status LED

On the carrier board, **KEY1** is STOP and holding **KEY2** for one second is RESUME. They follow the same rules as the touchscreen buttons. Enabling and disabling are only available on the touchscreen and from the PC. The RGB LED shows the most severe state, for example a slow red blink when the arm has no power and solid green in a PC motion mode.
