## Introduction
The QA462 is an improved version of the QA461. The drive capabilities are the same, but the current sensing and voltage sensing accuracy of the QA462 is much improved. As an example, below we can see the QA462 and QA461 measuring the same 10Ω ±0.1% resistor. The Y axis are set to ±1% on the left (QA462) plot, and ±5% on the right QA461 plot.  The ±0.1% tolerance translates to 9.990 to 10.010Ω and that is shown in green dashed lines on both plots. For the QA462 plot, we used both the 1Ω and 10Ω current sense ranges. Roughly, the QA462 current sensing is about 5X tighter than the Qa462. Note, too, the QA462 range is flat in the 10Ω sensing range out to nearly 100 kHz.

![image](https://github.com/user-attachments/assets/3bb7bd17-57ed-43e5-9f63-123bcdc9b612)


## Connecting the QA462
The QA462 is connected as shown below. The center ```OUTPUT``` connector goes to your load, which might be a speaker or a component. The output drive is single-ended, meaning the ```+``` terminal is driving and the ```-``` terminal is tied to ground. The QA462 input connects to the analyzer output. This QA462 has 20 dB of gain, meaning is you set the analyzer output to -20 dBV then the ```OUTPUT``` terminals will be driving at 0 dBV = 1 Vrms. 

![image](https://github.com/user-attachments/assets/d7b63bb4-2347-45fb-859e-08cb1ef16f7e)
