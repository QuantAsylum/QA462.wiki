## Introduction
The QA462 is an improved version of the QA461. The drive capabilities are the same, but the current sensing and voltage sensing accuracy of the QA462 is much improved. As an example, below we can see the QA462 and QA461 measuring the same 10Ω ±0.1% resistor. The Y axis are set to ±1% on the left (QA462) plot, and ±5% on the right QA461 plot.  The ±0.1% tolerance translates to 9.990 to 10.010Ω and that is shown in green dashed lines on both plots. For the QA462 plot, we used both the 1Ω and 10Ω current sense ranges. Roughly, the QA462 current sensing is about 5X tighter than the Qa462. Note, too, the QA462 range is flat in the 10Ω sensing range out to nearly 100 kHz.

![image](https://github.com/user-attachments/assets/3bb7bd17-57ed-43e5-9f63-123bcdc9b612)


## Connecting the QA462
The QA462 is connected as shown below. The center ```OUTPUT``` connector goes to your load, which might be a speaker or a component. The output drive is single-ended, meaning the ```+``` terminal is driving and the ```-``` terminal is tied to ground. The QA462 input connects to the analyzer output. This QA462 has 20 dB of gain, meaning is you set the analyzer output to -20 dBV then the ```OUTPUT``` terminals will be driven at 0 dBV = 1 Vrms. 

There is a ```MONITOR``` port that goes to the left channel of the analyzer. This port allows you monitor an attenuated (gain = -20 dB) version of the drive signal. There is also an ```ISENSE``` output that allows you monitor the current via a voltage that is proportional to the output current. This connects to the right channel. 

![image](https://github.com/user-attachments/assets/d7b63bb4-2347-45fb-859e-08cb1ef16f7e)

Note the setup above doesn't have a ground that is actually tied to earth ground. An easy way to get that is to connect the output of the analyzer via BNC to the input of a scope. Most scopes that plug-in to the wall will have their BNC shells at ground. And this will help with power-line hum showing up in your measurements. 

### Current Sense Gain Selection
The output current is sensed with a series resistor, and that differential voltage is then amplified by a laser-trimmed gain-of-50 instrumentation amp. On the top of the QA462 case, there's both a block diagram and table to help you understand the the application of the hardware:

![image](https://github.com/user-attachments/assets/6f4df290-1218-4f22-b916-95edff3634a0)

From the table, you can see the suggested sense resistor for your approximate loads. It's important to note that the sense resistor noted on the front panel of the QA462 is an effective sense resistor. The actual sense resistor is 1/50th of the effective value, due to the instrumentation amplifier. So, in the 100Ω range, your output sense resistor is 2Ω, but the effective sense resistor is 100Ω.

## Choosing your Input Ranges
The aim in making an accurate measurement of an impedance depends a lot on your sense resistor selection and the input range selection on the analyzer. In general, you want to keep both readings (voltage and current) below 0 dBV. 

### The QA40x ```MISC R, L and C Measurements``` Automated Test
The plug-in well use for characterizing components is shown below:

![image](https://github.com/user-attachments/assets/6256eb2c-b501-4d06-be18-422153da49b6)

The options for this plug-in are shown below:

![image](https://github.com/user-attachments/assets/899c0385-c7b4-4a79-8297-cfbe0af10cb9)

For an unknown component, you need to think about drive current. The QA462 has ±1.5A of drive current, and if you aren't careful, you can easily destroy a component with too much drive. Start with a small drive voltage, and get a feeling for the currents involved before increasing. A good place to start might be -40 dBV. 


