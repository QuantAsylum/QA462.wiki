## Introduction
The QA462 is an improved version of the QA461. The drive capabilities are the same, but the current sensing and voltage sensing accuracy of the QA462 is much improved. As an example, below we can see the QA462 and QA461 measuring the same 10Ω ±0.1% resistor. The Y axis are set to ±1% on the left (QA462) plot, and ±5% on the right QA461 plot.  The ±0.1% tolerance translates to 9.990 to 10.010Ω and that is shown in green dashed lines on both plots. For the QA462 plot, we used both the 1Ω and 10Ω current sense ranges. Roughly, the QA462 current sensing is about 5X tighter than the Qa462. Note, too, the QA462 range is flat in the 10Ω sensing range out to nearly 100 kHz.

![image](https://github.com/user-attachments/assets/3bb7bd17-57ed-43e5-9f63-123bcdc9b612)


## Connecting the QA462
The QA462 is connected as shown below. The center ```OUTPUT``` connector goes to your load, which might be a speaker or a component. The output drive is single-ended, meaning the ```+``` terminal is driving and the ```-``` terminal is tied to ground. The QA462 input connects to the analyzer output. This QA462 has 20 dB of gain, meaning is you set the analyzer output to -20 dBV then the ```OUTPUT``` terminals will be driven at 0 dBV = 1 Vrms. 

There is a ```MONITOR``` port that goes to the left channel of the analyzer. This port allows you monitor an attenuated (gain = -20 dB) version of the drive signal. There is also an ```ISENSE``` output that allows you monitor the current via a voltage that is proportional to the output current. This connects to the right channel. 

![image](https://github.com/user-attachments/assets/d7b63bb4-2347-45fb-859e-08cb1ef16f7e)

The setup above doesn't have a ground that is actually tied to earth ground. An easy way to get that is to connect the output of the analyzer via BNC to the input of a scope. Most scopes that plug-in to the wall will have their BNC shells at ground. And this will help with power-line hum showing up in your measurements. 

### Current Sense Gain Selection
The output current is sensed with a series resistor, and that differential voltage is then amplified by a laser-trimmed gain-of-50 instrumentation amp. On the top of the QA462 case, there's both a block diagram and table to help you understand the the application of the hardware:

![image](https://github.com/user-attachments/assets/6f4df290-1218-4f22-b916-95edff3634a0)

From the table, you can see the suggested sense resistor for your approximate loads. It's important to understand the sense resistor noted on the front panel of the QA462 is an effective sense resistor. The actual sense resistor is 1/50th of the effective value, due to the instrumentation amplifier. So, in the 100Ω range, your output sense resistor is 2Ω, but the effective sense resistor is 100Ω.

## Choosing your Input Ranges
The aim in making an accurate measurement of an impedance depends a lot on your sense resistor selection and the input range selection on the analyzer. In general, you want to keep both readings (voltage and current) below 0 dBV. 

### The QA40x ```MISC R, L and C Measurements``` Automated Test
The plug-in well use for characterizing components is shown below:

![image](https://github.com/user-attachments/assets/6256eb2c-b501-4d06-be18-422153da49b6)

The options for this plug-in are shown below:

![image](https://github.com/user-attachments/assets/899c0385-c7b4-4a79-8297-cfbe0af10cb9)

For an unknown component, you need to think about drive current. The QA462 has ±1.5A of drive current, and if you aren't careful, you can easily destroy a component with too much drive. Start with a small drive voltage, and get a feeling for the currents involved before increasing. A good place to start might be -40 dBV, which after the QA462 gain will be about 300 mV.

In preparation for the sweep, do the following:

1) File -> New Settings. This puts the QA40x software and hardware in a known state. 
2) Select the 192k sample rate
3) On the QA462, ensure the ```ILIMIT``` is set to ```HI``` and the 1Ω ```ISENSE``` range is selected. 
4) Attach a 10 ohm resistor to the ```OUTTPUT``` of the QA462

We can then run the test with the following parameters. Here, we're driving the QA462 at -40 dBV and we've specified the 1Ω sense resistor, and we've indicated the voltage input has been attenuated by -20 dB.

![image](https://github.com/user-attachments/assets/e3b75635-094e-4d57-9a83-7ecc7b6038d5)

Once the tests run, we'll see the following from the automated test. In the plot, we can see the correct value of the component, but it tends to show a lot of noise. 

![image](https://github.com/user-attachments/assets/450c8894-da17-4f71-956e-8c4fdd180c20)

Let's refer back to the main screen. Note what we see here is the current voltage are on top of each other (the right red trace is behind the blue trace). And this makes sense because we're using a 1 ohm sense resistor: The measured voltage is the same as the measured current. Note, too, that the attenuator is on.

![image](https://github.com/user-attachments/assets/8a3ea8c1-1339-48f8-9875-e9f25b82db22)

So, let's tighten up our last measurement. We know the resistor is approximately 10 ohms. And we know that 1V of drive into a 10 ohm resistor will be 100 mW, which this resistor can handle. So, let's drive the resistor at -5 dBV to back off a bit on the power. With the 20 dB of QA462 gain, that means -25 dBV of drive. We can expect the current will come in at -25 dBV too. And so, with both well below 0 dBV, we can switch to the 0 dBV range on the analyzer. 

![image](https://github.com/user-attachments/assets/b0623260-7895-4085-8db5-050ae345ca6e)

Now we run and we get the following impedance plot:

![image](https://github.com/user-attachments/assets/82d84d58-d3b7-49ba-9cd6-8b9091d7d7a0)

And the main window plot is as follows. The noise on the current sense is much improved. 

![image](https://github.com/user-attachments/assets/92246b57-3b8b-46d4-a1a1-adbd77028e53)

But we can improve things further. Note our current trace is -25 dBV below the 0 dBV full scale. If we shift to the 10Ω sense resistor (press the button on the QA462 to select it, and change the sense resistor option in the MISC RLC options dialog), we'd expect the current sense trace to improve by another 20 dB. And sure enough we can see the red current sense trace at around -5 dBV.

![image](https://github.com/user-attachments/assets/6ca18549-d6ca-43c6-b6a6-b0dab50513b5)

And the impedance trace appears as follows:

![image](https://github.com/user-attachments/assets/d87dba17-7c0f-4d83-a75b-747201da3b06)

We can zoom the axis of the impedance plot to ±1% and see just how clean the plot is up to nearly 100 kHz. And the noise is well within 1% Y axis limits:

![image](https://github.com/user-attachments/assets/84da6acc-0c66-4237-b5dc-3b5033c53638)

And we could also enable the Plot Reactance checkbox and see the resistor inductance is around 200 nH

![image](https://github.com/user-attachments/assets/30628d01-b9d1-4c95-bdf1-f4565a512041)

## Testing an Inductor
We can repeat the exercise with a 100mH ±5% inductor. For this particular part, ([TDK B82144A2106J000](https://www.digikey.com/en/products/detail/epcos-tdk-electronics/B82144A2106J000/3501347)) we can see the inductance is specified for 10 kHz.

![image](https://github.com/user-attachments/assets/485e67a9-9375-4412-a498-36b4a2f74fdd)


We'll start again at -40 dBV of drive and keep the 10 ohm sense, but this time we'll ask to see reactance:

![image](https://github.com/user-attachments/assets/c0e0ee74-881c-4f4a-bb34-8441fc163f71)

The first run gives us the following. We can see the current at 100 Hz is -42 dBV, and 10X higher than actual because of the 10 ohm sense resistor. So, our first run has the current very low. Looking at the inductor, we might decide based on its size that we'd like to test at 10 mA, which is -40 dBV through a 1 sense resistor. But it'd also be -20 dBV through a 10 ohm sense resistor, and 0 dBV through the 100 ohm sense resistor. 

![image](https://github.com/user-attachments/assets/da03a02b-a87b-46e9-8b1b-9d7c7ea88bee)

Let's switch to the 100 ohm sense resistor. We'd expect the sense current to rise another 20 dB, and it does. But more importantly, the right side of the current sense is very clean:

![image](https://github.com/user-attachments/assets/8d1e5097-c11a-4680-8793-f2783f1ca4b0)

From the above, we can see we can bump the drive voltage up 10 dB. That will result in the current increasing 10 dB, which will still be below the 0 dBV full scale input:

![image](https://github.com/user-attachments/assets/d17edfb4-5718-4730-b2e2-b702f6ea324d)

And finally, with the ranges where we want them, let's look at the inductance plot with the inductance limits set to the ±5 of the 10 mH inductor. And you can see at 10 kHz (where the inductor is specified) we're within the 5% window. 

![image](https://github.com/user-attachments/assets/7c82afa2-6ae3-49f3-9986-a7b9dc5c07dc)

## Testing a Capacitor
Using the same optimizations shown above, let's take a look at a 10nF ±1% cap, Kemet PN C410C103F3G5TA. Kemet specified the capacitance at 1 kHz (±50 Hz) and 1V drive voltage.

![image](https://github.com/user-attachments/assets/5322b3e3-95cd-4cf9-8d04-51fdfd70d599)

With -20 dBV of drive out of the analyzer (0 dBV drive out of the QA462 into the capacitor) and 100Ω sense, we arrive the following:

![image](https://github.com/user-attachments/assets/7ee0e776-15de-49d2-82e6-bb5766dd7504)

And the impedance plot with the capacitance limits set to ±1%. Here we can see we're within the cap specs at 1 kHz, but the trace is very noisy primarily due to the very small reactance being measured. At low frequencies, the capacitor impedance is nearly 200 kΩ, suggesting a 1000 ohm effective sense resistor might be beneficial in a future version. 

![image](https://github.com/user-attachments/assets/1df1002b-45d7-4645-9af4-88764fedebdc)

And again for a 1uF ±20% we get the following using -10 dBV of drive and 1 ohm sense:

![image](https://github.com/user-attachments/assets/7a6786db-945a-4419-b995-9bfc4694d167)

And the resulting impedance plot is shown below. This particular cap (Wurth 860020672005) is rated at 1uF ±20% at 125 Hz.

![image](https://github.com/user-attachments/assets/94608cf9-994d-42d3-a0bd-e170573ae634)





























