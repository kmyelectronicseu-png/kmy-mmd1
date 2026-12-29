# KMY MMD-100 User Guide

This guide describes version **1.4.1** of the KMY MMD-100 app (December 2026).

KMY MMD-100 is a test instrument for finding faults on electronic boards. With the board unpowered, it applies a small test signal to the point you touch with the probe and draws the current-voltage curve of that point. You can save the curves of a good board and compare them with a faulty board, or measure two boards at the same time with two probes. The device also has a two-channel oscilloscope and a multimeter.

## Part A: Overview

### 1. What the device does

You can use the device for three different purposes.

**In the curve test**, a test signal that you set precisely is applied to a point on an unpowered board, and the characteristic current-voltage (V-I) curve of that point is drawn. Parts such as resistors, capacitors, inductors and diodes each give a curve of their own. This makes it easier to tell the curve of a good part from that of a faulty one.

**In board record and board test**, you load a photo of a good board into the app and measure and save the points on the board one by one. When you test another board that is faulty, the app compares each point in turn with the reference board in the record and shows the points whose curves differ on the photo of the board. You can also get the results as an Excel report and use it to review the faulty components or areas of the board all in one place.

**The oscilloscope and multimeter** are for watching signals and measuring voltages on working, that is powered, circuits. In these two modes the device does not output a signal; it only measures.

> **Warning:** Before you start a curve test, switch off the power to the board and make sure the capacitors on the board are discharged. A curve test on a powered board can damage the KMY MMD-100. In oscilloscope and multimeter modes, apply no more than ±50 V to the probes. Voltages above this limit also damage the device. For detailed technical information, see the [datasheet](https://github.com/kmyelectronicseu-png/kmy-mmd1/blob/main/docs/pdf/kmy-mmd100-datasheet-tr.pdf) (in Turkish).

### 2. Device and connections

![Device overview](images/en/device-overview.jpg)

The front panel has four banana sockets that fit standard 4 mm multimeter probes. The two outer sockets are **Probe 1** and **Probe 2**, and the two middle sockets are ground (**GND**). Touch one end of the board or component you are measuring to the signal line and the other end to the GND line; otherwise you cannot measure the current-voltage characteristic. When you test or record a board, we recommend connecting the device's GND probe to the board's GND and leaving it there, and moving the signal probe from one measurement point to the next. This makes your work much easier.

The rear panel has a 12 V adapter input and a USB-C port. The USB-C port is used both for communication and for updating the device software. The device is powered only from the 12 V adapter. The USB-C side has galvanic isolation.

### 3. What you need

The 12 V adapter we ship with the device is all you need to run it. To use it with a computer, you need 64-bit Windows 10 or Windows 11 and a USB cable.

The computer app can connect to the device both with a USB cable and over Wi-Fi. When the app is not connected to the device by USB, the device's Wi-Fi turns on by itself. Out of the box, the device broadcasts a network named **KMY MMD-100** with no password. Connect your phone or computer to this network, then connect to the device from the app. To change the Wi-Fi settings, see section 17.

To use it with a phone or tablet, you need Android 7.0 or later and a 64-bit ARM processor. The mobile app connects to the device only over Wi-Fi.

## Part B: Installation and first connection

### 4. Installing the app

#### Windows

1. Open the [latest release page](https://github.com/kmyelectronicseu-png/kmy-mmd1/releases/latest).
2. Download and run **KMY-MMD-100-Kurulum.exe**.
3. Choose the setup language. This only sets the language of the setup screens; you can change the app language later in **Settings**.
4. Complete the steps. The app is installed in the `%LocalAppData%\Programs\KMY MMD-100` folder.

#### Android

1. Download **KMY-MMD-100-Mobil.apk** from the same page and open it.
2. If the phone asks for permission, turn on "Allow from this source" and complete the installation.

The mobile app connects to the device only over Wi-Fi. The measurement, comparison and board test functions are the same as on the computer. You cannot update the device's own software from a phone; for that you need a computer and a USB cable.

### 5. Connecting to the device for the first time

Plug the 12 V adapter into the device. Connect the device to the computer with the USB cable and open the **KMY MMD-100** app. Select the device's COM port from the list at the top and press **Connect**.

After power is applied, the device takes about 13-15 seconds to get ready. During this time you cannot use the test output or select a mode. Keep this time in mind when you connect to the device.

If you get a connection error right after plugging in the cable, wait a few seconds and try again. If that does not help, unplug the adapter and plug it back in. If the problem continues, write to us at [kmyelectronics.eu@gmail.com](mailto:kmyelectronics.eu@gmail.com). All our contact details are in section 22.

### 6. First measurement

For a first try, take a resistor of known value between 100 Ω and 10 kΩ.

1. Connect one end of the resistor to **Probe 1** and the other end to the **GND** socket next to it.
2. Set **Voltage** to **Low** and **Current Range** to **Medium**.
3. Press the **Output** button to turn the output on.
4. The graph shows a sloping line through the center. The result card below it shows the impedance of the resistor, with an angle close to 0°.
5. To end the measurement, press **Output** again.

You can find the characteristic curves of other electronic components in section 9.

## Part C: Curve test

### 7. How the curve test works

![Main window](images/en/main-window.png)

The main window has the measurement settings on the left, the graph in the middle, and the **Compare**, **Board Record** and **Board Test** tabs on the right.

The device applies a sine-shaped voltage between the two ends the probe is connected to and, at the same time, measures the current that flows. The graph plots current against voltage. A resistor gives a sloping line, a capacitor or an inductor gives an ellipse, and a diode gives a line that bends at one point.

The curve shows the combined characteristic behavior of all the components between the two ends. You can measure with **Probe 1** or **Probe 2** alone, or use both probes at the same time in **Synced** mode.

### 8. Basic settings

The **Simple** view has three settings: voltage, frequency and current range. Voltage and frequency each have four options.

| Option | Voltage (peak) | Frequency |
| :--- | :---: | :---: |
| **Low** | 2.5 V | 10 Hz |
| **Mid-1** | 5 V | 50 Hz |
| **Mid-2** | 10 V | 100 Hz |
| **High** | 15 V | 1000 Hz |

The voltage is the peak value of the test signal. On a part you do not know, it is best to start measuring at the lowest voltage. Parts such as diodes do not start to conduct until they reach a certain voltage; if you cannot see a bend in the curve, raise the voltage by one step.

Frequency changes the shape of the curve for parts such as capacitors and inductors. A resistor's curve does not change with frequency. For example, a 100 nF capacitor looks almost like a thin line at 10 Hz and turns into a clear ellipse at 1000 Hz.

The current range sets how finely the device measures current.

| Range | When |
| :--- | :--- |
| **Fine** | Use it when you measure capacitors, high-value resistors and parts that draw very little current |
| **Medium** | You can use it as a standard starting range on parts you do not know |
| **Coarse** | You can use it when you test low-value resistors, conducting diodes and parts that draw a lot of current |

If the top of the curve is cut off, or a warning on the screen says the signal is at its limit, lower the voltage or change the current range. On a part that draws little current, the **Coarse** range may show a flat, horizontal line. If this happens, switch to **Fine** and measure again. A horizontal line alone does not mean that the part is faulty.

### 9. Result card and example curves

The result card below the graph shows the impedance of the point you measure, for example **Impedance 1.00 kΩ ∠0°**. The first number is the size (magnitude) of the impedance, and the number after the ∠ sign is the phase angle. The angle gives you an idea of what the part is: it is close to 0° for a resistor, -90° for a capacitor and +90° for an inductor. Angles in between show that a resistor is combined with a capacitor or an inductor.

If there is no connection between the two ends, the card shows **OPEN CIRCUIT**; if the ends are shorted together, it shows **SHORT CIRCUIT**. For parts that start to conduct above a certain voltage, such as diodes, the forward threshold also appears below the card, for example **Forward threshold 0.62 V @ 1 mA**.

If you want to see an equivalent circuit for the test signal you apply, turn on **Equivalent Circuit**, which is still in BETA, in the **Visibility** tab (section 10).

The KMY MMD-100 always measures between two ends. On a part with three legs, such as a transistor or a MOSFET, you know which two legs you are measuring, but the device cannot know. The result shows only the characteristic curve between those two legs. For this reason, the user is responsible for having the technical knowledge to interpret what the measurements show.

The examples below show the curve shapes you will see when you examine common electronic components.

#### Resistor

Gives a sloping line through the center. The smaller the resistance, the steeper the line; the larger the resistance, the flatter the line. Changing the frequency does not change the line.

![Resistor curve](images/en/curve-resistor.png)

#### Capacitor

Draws an ellipse. As the frequency goes up, the ellipse gets wider; as it goes down, the ellipse gets thinner.

![Capacitor curve](images/en/curve-capacitor.png)

#### Inductor

An inductor also draws an ellipse, but unlike a capacitor, the ellipse gets thinner as the frequency goes up and wider as it goes down. Low-value inductors have a very low impedance at the test frequencies. So for most inductors it is normal to see a steep line, close to a short circuit. The KMY MMD-100 is not an LCR meter. You can spot an open inductor from its curve right away, but to check the value of an inductor you need an LCR meter.

![Inductor curve](images/en/curve-inductor.png)

#### Capacitor and ESR

The internal resistance of a capacitor (ESR) tilts the ellipse. The angle on the result card also moves from -90° toward 0°. You can use this when you look for capacitor faults. In electrolytic capacitors that have dried out or aged, the ESR goes up and the ellipse looks more tilted than for a good capacitor. Compare the capacitor you suspect with a good capacitor of the same value or with the reference board.

![Capacitor + ESR curve](images/en/curve-capacitor-esr.png)

#### Diode

In the reverse direction you see a flat horizontal line, and in the forward direction a bend where the curve rises quickly after a certain voltage. For a silicon diode this threshold is around 0.6-0.7 V. It is lower for Schottky diodes and higher for LEDs.

![Diode curve](images/en/curve-diode.png)

#### Zener diode

In the forward direction it conducts like a normal diode; in the reverse direction it breaks down when it reaches the zener voltage. The test voltage is at most 15 V, so if the zener voltage is above that, you do not see the breakdown in the reverse direction.

![Zener curve](images/en/curve-zener.png)

#### TVS diode

A unidirectional TVS gives a curve similar to a zener diode. With a bidirectional TVS you see a symmetrical curve that breaks down at the same voltage in both directions.

![Bidirectional TVS curve](images/en/curve-tvs-bidirectional.png)

#### MOSFET gate-source

In a MOSFET the gate is insulated, so very little current flows. In small MOSFETs the gate capacitance is a few pF, too small to measure, and the card may show **OPEN CIRCUIT**. In power MOSFETs, a capacitance of a few nF draws a thin ellipse. Here, seeing an open circuit does not by itself mean a fault.

![MOSFET gate-source curve](images/en/curve-mosfet-gs.png)

#### MOSFET drain-source

When the gate is left open or shorted to the source, you see the body diode inside the MOSFET between drain and source. Its threshold may be a little higher than that of an ordinary signal diode.

![MOSFET drain-source curve](images/en/curve-mosfet-ds.png)

#### Transistor base-emitter

Behaves like a diode. The threshold is usually 0.65-0.70 V.

![Transistor base-emitter curve](images/en/curve-transistor-be.png)

#### Transistor base-collector

This is also like a diode. Its threshold may be a little lower than that of the base-emitter.

![Transistor base-collector curve](images/en/curve-transistor-bc.png)

#### Transistor collector-emitter

With the base left open, no current flows between collector and emitter, and the card may show **OPEN CIRCUIT**. The base is not driven, so this is normal and does not mean a fault.

![Transistor collector-emitter curve](images/en/curve-transistor-ce.png)

When you measure on a board, other paths connected in parallel with the part also affect the result. If you are not sure about the result, you may need to lift one leg of the part from the board and measure again.

### 10. Advanced settings

![Advanced panel](images/en/advanced-panel.png)

In the **Advanced** view you can set the voltage to any value from 0.1 V to 15 V and the frequency to any value from 1 Hz to 1000 Hz. The new value is applied right away while you drag the slider. To reach an exact value use the **−** and **+** buttons; the voltage changes in steps of 0.05 V and the frequency in steps of 1 Hz. Working at 1 Hz is a feature that most similar devices do not have.

For **Waveform** you can choose sine, triangle, square, sawtooth or DC.

**Manual bias** moves the center of the test signal above or below zero. The value keeps changing as long as you hold down the arrow buttons. You can set the size of each step to 10 mV, 100 mV or 1 V. **Reset** brings the center back to zero. This setting is off at the start; leave it off unless you are doing a special test.

In this view, **Current Range** is selected separately for each probe. When you compare, use the same range on both probes; otherwise the curves do not line up and the comparison may be wrong.

When **Auto Detect** is on, the app chooses the voltage, frequency and current range itself, based on the part you touch.

**AUTO-OPTIMIZE** searches once for a suitable setting for your test point and sets the device to suitable settings for measuring that point.

In **Sweep** mode, one of voltage, frequency or current range is changed step by step while the other two stay fixed, and the results are drawn on top of each other. For example, if the curve changes during a frequency sweep, the part has a capacitor or inductor effect. If it does not change, the part behaves like a resistor.

The **Visibility** tab has three options. **Reference** shows the saved curve together with the live measurement. **Equivalent Circuit** draws a simple circuit diagram worked out from the measurement. This way you can see what kind of circuit the point behaves like at the settings you chose. When you change the voltage, frequency or current range, this diagram may change too. Because the feature is still experimental, it is marked **BETA** and is off when you first open the app. **Freeze** holds the curve of the point you measured on the screen. After you freeze it, the curve stays on the screen even if you take the probe off that point.

### 11. Measuring with two probes and synced mode

When **Probe 1** or **Probe 2** is selected on its own, the test signal goes only to that probe. In **Synced** mode both probes are driven with the same signal at the same time. To compare two parts side by side, live, you need to use this mode.

If the loads on the two probes are very different, a yellow warning appears on the screen; on a phone, this warning appears in the status strip at the top. For example, when one of the probes is not connected to anything, the reading of the other may be off by about 1%. The warning does not make the measurement invalid; it only tells you to pay attention. If you want a more precise result, switch to **Probe 1** or **Probe 2** mode and measure with one probe.

## Part D: Comparison and board test

### 12. Comparison

![Compare panel](images/en/compare-panel.png)

The **Compare** panel has three options.

When **Off** is selected, no comparison is made.

**Live ↔ Reference** compares the current curve with a curve you saved earlier. When you press **Capture Reference**, the curve on the screen becomes the reference. You can save the reference to a file and load it again later.

**Probe 1 ↔ Probe 2** compares the curves of the two probes live. You put the good board and the faulty board side by side and touch the probes to the same point on both boards. Because the two measurements are made at the same time, differences that come from time or the environment do not affect the result.

The app works out how similar the two curves are as a percentage and compares this with the threshold you choose. If the similarity is above the threshold, it shows **MATCH**; if it is below, it shows **NO MATCH**. The threshold is 90% at the start. **Critical-region sensitivity** (Off, Normal, High) gives more weight to differences where the curve bends, which lets you compare parts such as diodes more precisely.

If there is no measurable current, **NO READING** is shown instead of a result. In this case, check the probe contact and the current range.

A NO MATCH result tells you that the point differs from the reference; it does not say for certain that the part is faulty. When you decide, you also need to take into account how the circuit is built and your other measurements.

### 13. Board record and board test

Board recording speeds up your work when you deal with many boards of the same model. Once you have recorded the points of a good board, you can test every board against this record.

#### Recording a good board

![Board record](images/en/board-record-interface.png)

1. Select a project folder. The board photo and the test points are kept in the folder you select. You can copy the folder to another computer and open it there too.
2. Add a photo of the board. A sharp photo without shadows, taken straight from above, will make your work easier.
3. Turn the output on and record the points in one of the two ways below.
4. To change the test order, drag and drop the points.

You do not need to touch the computer to measure, so both hands can stay on the probes. When the probe touches a point, the app waits for the curve to settle and takes the measurement by itself. You hear a sound when the measurement is done, and then you can lift the probe.

**Single point:** Touch the point and lift the probe when you hear the sound. The measurement is held until you save it. Mark the point on the photo, give it a name such as R14, C7 or U3-1 and press **RECORD POINT**. If you prefer, you can mark the point first and measure afterwards.

**In sequence:** This way is faster when you have many points to record. First mark all the points on the photo in order, then press **START RECORDING**. The app shows the next point on the photo. The point is saved when you touch it, and the app moves on when you lift the probe. **Undo** deletes the last record and goes back to that point, **Skip** leaves the point for later.

When **Multi-stage signature** is on, each point is recorded at 3 or 4 different voltages and frequencies. Recording takes longer, but during the test the point is also compared under different conditions. You hear a short tick at each stage and the measurement sound when all of them are done. If you lift the probe before the measurement sound, the app tells you. In that case touch the same point again.

#### Testing a board

![Board test](images/en/board-test-interface.png)

Press **Start Test** and touch the probe to the points in order. Each measurement is compared automatically with the recorded measurement of that point. When the measurement matches the record, the point is marked as passed and the app moves on to the next point by itself. If it does not match, the app waits at that point: make sure the probe is touching the point properly, and if the result does not change, press **Mark Mismatch**. The point is marked as a mismatch with the current similarity percentage and the test moves on to the next point. Points that do not match are shown with a red mark on the photo. At the end of the test you can tap these points in the list or on the photo to measure them again.

You can pause the test, or skip a point if you want. A skipped point is marked as skipped, not in red. **Test Remaining** completes the points that have not been measured yet and the skipped ones.

With **Export Excel Report** you can export the results to an Excel file. The report has three sheets: the result of each point, a summary, and a pass/fail map of the board.

## Part E: Oscilloscope and multimeter

### 14. Oscilloscope

![Oscilloscope mode](images/en/oscilloscope-mode.png)

In oscilloscope mode the device does not output a signal; the probes only measure signals coming from outside. The inputs accept voltages up to ±50 V. Channel 1 is drawn in cyan and Channel 2 in yellow. These are the same colors as Probe 1 and Probe 2 in the curve test.

You can choose a timebase from 1 µs/div to 2 s/div. The app sets the sample rate itself to suit the timebase and shows it on the screen. At 5 ms/div and faster timebases, the device captures the signal at high speed, one block at a time. With one channel on, the rate goes up to 857 kS/s; with two channels on, up to 428 kS/s per channel. At 10 ms/div and slower timebases, the signal flows without breaks, and several samples are averaged to reduce noise. At the fastest timebases the DC level is read less precisely; to measure a DC voltage precisely, use multimeter mode.

#### Trigger and display

The **AUTO** button sets the timebase, vertical scale, position and trigger level itself to suit the signal. If it cannot find a meaningful signal, it leaves the scale at a safe, wide setting.

Of the trigger modes, **Auto** refreshes the screen even when no trigger comes. **Normal** refreshes only when a trigger comes. **Single** captures one image at the next trigger and stops. The **50%** button puts the trigger level exactly in the middle of the signal. You can move the baseline and the trigger marker by dragging them with the mouse.

**Averaging** shows the average of the last 4, 16, 64 or 256 captures of a repeating signal and reduces noise. Only triggered captures go into the average. An indicator on the screen such as "Avg 12/64" tells you how many captures have been collected. It is off at the start.

**Interpolation** sets how the gaps between samples are drawn at the fastest timebases. **Linear** joins the samples with straight lines. **sin(x)/x** gives a smoother drawing that is closer to the signal. Linear is selected at the start.

#### Extra tools

When **CH1−CH2** is on, the difference voltage between Channel 1 and Channel 2 is drawn as a separate trace.

When **Persistence** is on, the latest captures stay on the screen as faint traces. This makes it easier to see glitches that come now and then, and jitter.

With **Reference waveform** you can store the waveform on the screen and show it over the live signal. Store the waveform of a point on a good board with **Save current**, then look at the same point on the faulty board. The stored waveform appears on the screen as **REF**. You turn it on and off with **Show**, and delete it with **Delete reference**.

When **Statistics** is on, each value in the measurement strip also shows the smallest and largest value seen so far.

#### Measurements, recording and export

The measurement strip shows **Vpp**, **Mean**, **Vrms** and **Frequency**. You choose which of the 11 measurements in total are shown. Voltages are shown in volts, with up to three digits after the decimal point.

**REVIEW** stops the live stream. The app keeps recording the last 20 seconds in the background, so you can go back in this recording and zoom in on any moment you want. The mouse wheel zooms in where the pointer is, and dragging an empty area moves the recording in time. With the **Previous trigger point** and **Next trigger point** buttons you move between the trigger points in the recording. The 20-second recording is kept at 10 ms/div and slower timebases; at faster timebases you can review the last captured block.

On a computer you can also do some things from the keyboard:

| Key | What it does |
| :--- | :--- |
| Space | Stops or resumes the stream |
| S | Single capture |
| ← / → | Moves back and forward in the recording |
| Home / End | Goes to the start and end of the recording |
| + / − | Zooms in, zooms out |

You can save the screen as a PNG image, and the data shown on the screen as a CSV file. You can examine the data in the CSV file in spreadsheet programs or with AI tools.

### 15. Multimeter

![Multimeter mode](images/en/multimeter-mode.png)

The two probes measure voltage independently of each other, at the same time. The device itself decides whether the voltage is AC or DC and selects the measurement range. Values are shown in volts with three decimal places, for example **0.068 V**. The switch in the top right corner of each probe card turns that channel on or off.

**REL** takes the value at the moment you press it as zero, and then shows only the difference. **MIN/MAX** keeps the lowest and highest values seen during the measurement. **HOLD** freezes the value on the screen.

In this mode, too, the device does not output a signal. Make sure the channel you want to measure with is on. A probe that is not connected to anything can pick up interference from the air and show a value other than zero; this is normal.

## Part F: Settings and connection

### 16. Settings

![Settings](images/en/settings-device.png)

You open **Settings** from the gear icon in the top bar. This is where you choose the app language: Turkish, English, German, Spanish or French.

Settings also show the device's software version and serial number, the Wi-Fi setup and a link to this guide. You can see the app version in the **About** section. You can find information about updates in section 19.

### 17. Using Wi-Fi

![Wi-Fi setup](images/en/wifi-setup.png)

You can connect to the device over Wi-Fi in two ways.

When **Connect to a network** is selected, the device joins the Wi-Fi network at your home or workplace. If your computer or phone is on the same network, it sees the device, and you can connect to it from the app over Wi-Fi.

When **Broadcast own network** is selected, the device opens its own Wi-Fi network and you connect directly to this network. For the app to see the device, your phone or computer must be connected to this network. This network has no internet; as long as you stay connected to it, your phone or computer cannot reach the internet over Wi-Fi.

#### Setup from the app

1. Connect the device by USB and open **Settings → Wi-Fi Setup**.
2. Choose the connection method, then type the network name and password. With **Broadcast own network**, the password must be at least 8 characters; if you leave it empty, the network has no password.
3. If you chose **Connect to a network**, you can set **IP address** to **Automatic** or **Static**. For an easy setup, leave it at **Automatic**. If you want the device to always be at the same address, choose **Static** and enter the IP address, gateway and subnet mask. To avoid an IP conflict, no other device on your network should use this address.
4. Press **Send to Device**, then unplug the USB cable.

After these steps the app waits for the device to join the network; this can take up to 15 seconds. When the device appears in the Wi-Fi list, press **Connect**, and the app connects to the device over the network.

If the device cannot be found on the network, the app warns you. In that case, check that the device is on, that the USB cable is unplugged, and that the computer is on the same network as the device.

#### Setup from a browser

A device whose Wi-Fi has not been set up, or has been reset, broadcasts a network named **KMY MMD-100** with no password. With the USB cable unplugged, connect to this network with your phone or computer. The setup page opens by itself; if it does not, type **192.168.4.1** in the browser.

#### If the device is not in the list

Some routers do not let the devices on the network see each other. In this case you can type the device's IP address by hand. On a computer, use the **Manual IP Address** icon; on Android, this field is at the bottom of the connection screen. You can find the address in your router's list of connected devices. If you gave the device a static IP, type that address.

The device accepts only one connection at a time. If another computer or phone is connected, the device shows as **BUSY** in the list.

If the Wi-Fi connection drops, the app reconnects by itself. If the interruption was shorter than 30 seconds, the test output also turns on again with the same settings and a message on the screen tells you so. After a longer interruption the output stays off; turn it on yourself to continue.

**Reset Settings** erases the Wi-Fi settings saved in the device. The device starts broadcasting the **KMY MMD-100** network again.

### 18. Using a phone or tablet

The Android app has all the measurement, comparison and board test functions of the computer app.

When you switch to another app or the screen turns off, the connection to the device continues, and the test output stays on if it was on. Turn the output off before you touch the part. When you remove the app from the list of recent apps, the connection closes as well.

The status strip at the top of the screen opens when you tap it or pull it down. Here you see the connection status, warnings and, if a setting is locked, the reason. The **Tools**, **Settings** and **Connect / Disconnect** shortcuts are also here. When an important warning comes in, the strip opens by itself.

The control strip at the bottom opens when you tap it or pull it up, and it stays at the height where you leave it. This strip holds the measurement settings, the choice of Curve Test, Oscilloscope or Multimeter, and shortcuts for voltage, frequency and current range.

![Mobile interface](images/en/mobile-interface.png)

**Compare**, **Board Record** and **Board Test** are in the **Tools** menu. General settings are in **Settings**. From the connection panel you can scan the network, connect to the device's own network or type the IP address by hand.

On a phone, board projects, Excel reports and oscilloscope recordings are kept in the app's own folder (`Android/data/com.kmy.mmd100/files`). You pick the board photo from the gallery. When an Excel report or an oscilloscope recording is created, you can use the **Share** button in the notification at the bottom of the screen to send the file by e-mail, through a messaging app or to Drive. You can also get to these files by connecting the phone to a computer with a USB cable.

The device software cannot be updated from a phone, but the mobile app itself can be updated. When a new version comes out, the update button in **Settings** downloads it, and you confirm on the installation screen that the phone opens.

### 19. Updates

The update section in **Settings** checks whether there is a new version of the app and of the device software. The app closes while it updates and opens again with the new version; this is normal.

You do not need the device connected to update the app. The device software, however, is updated only from a computer, with the USB cable connected; it cannot be updated over Wi-Fi or from a phone.

Checking for updates needs an internet connection. If there is no internet, the app warns you and the update cannot be done.

## Part G: Technical information and troubleshooting

### 20. Specifications

| Feature | Value |
| :--- | :--- |
| Test voltage | Up to ±15 V (peak) |
| Test current | Up to ±15 mA |
| Test frequency | 1 Hz – 1 kHz |
| Probe inputs | 2 active + 2 ground |
| Oscilloscope and multimeter channels | 2 |
| Input voltage range | ±50 V |
| Oscilloscope bandwidth | 50 kHz |
| Sample rate | 857 kS/s with one channel, 428 kS/s per channel with two channels |
| Timebase | 1 µs/div – 2 s/div |
| Continuous recording | Last 20 seconds (at 10 ms/div and slower timebases) |
| Connection | USB-C, Wi-Fi |
| Power | 12 V adapter |

#### Safety

* Before a curve test, switch off the power to the board and wait for large capacitors to discharge.
* The test signal is output only in the curve test. In oscilloscope and multimeter modes the device does not output a signal.
* In oscilloscope and multimeter modes, apply no more than ±50 V to the probes.
* The round red emergency stop button next to the output button cuts the test output at once.
* The test output does not turn on until the device has finished getting ready at startup. You can turn the output on about 15 seconds after you power the device.
* The device is not made to measure mains voltage. Do not connect the probes to a wall outlet or to high-voltage lines.

### 21. Troubleshooting

**The device does not appear in the list.** Check that the 12 V adapter is plugged in, and check the USB cable and the computer's USB port. If you use Wi-Fi, make sure the computer and the device are on the same network; if needed, enter the IP address by hand.

**I am connected, but the settings are locked.** At startup the device takes 13-15 seconds to get ready. When this time is over, the lock is removed.

**The test output does not turn on.** Wait for the device to finish getting ready at startup. If it still does not turn on, unplug the adapter and plug it back in. If the problem continues, write to us.

**The warning "The device switched the output off by itself" appears.** When the connection drops for a few seconds, the device turns off the test output for safety. Turn the output on again and carry on where you left off.

**The warning "The connection to the device was lost" appears.** This means the connection was down for a longer time. Press **Connect** to connect again.

**The curve is a flat, horizontal line.** Check the probe contact, the test voltage and the current range. Raise the voltage by one step or switch to the **Fine** range.

**NO READING is shown.** Make sure the probe is really making contact. For parts that draw very little current, try the **Fine** range.

**BUSY is shown.** Another computer or phone is connected to the device. Close the connection there.

**The measurements drift.** Unplug the adapter and plug it back in. If the drift continues, contact us by e-mail for technical support.

**The waveform on the oscilloscope looks distorted.** Choose a timebase that suits the signal, or press **AUTO**. At very slow timebases, fast-changing signals are averaged and look flattened.

**The phone cannot find the device.** Make sure the phone and the device are on the same network. If the device is broadcasting its own network, the phone must be connected to that network.

**The Android update does not install ("App not installed").** Uninstall the old version and install the new version from the release page. Uninstalling also deletes the board projects and reports on the phone, so if you have important files, back them up first.

### 22. Contact

You can contact us with your questions and support requests:

* E-mail: [kmyelectronics.eu@gmail.com](mailto:kmyelectronics.eu@gmail.com)
* [GitHub product page](https://github.com/kmyelectronicseu-png/kmy-mmd1)
* YouTube: [KMY Electronics](https://www.youtube.com/@KMYELECTRONICS)
