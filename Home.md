A few things that are perhaps worthy of note...

# Incremental rotary encoders
An [incremental rotary encoder](https://en.wikipedia.org/wiki/Rotary_encoder#Incremental_rotary_encoder) is an interesting beast.  As the encoder is rotated, two switches toggle repeatedly between on and off. The cycles are offset, such that the switches cycle through the pattern 00-01-11-10 repeatedly. This is called quadrature encoding. Many encoders also "click" into detents in certain spots - typically once per quadrature cycle, but sometimes twice per cycle. If you track the last read state and the current state (and do so quickly enough), you can easily detect whether the encoder has been rotated, and if so which way.  You likely only should be interested in patterns that result in the encoder being in a detent. Depending on the encoder, there will be a different number of detents per full rotation of encoder (for example, the encoder I used for this project has 20 detents per rotation).

Note that in the real world, there will be some ["bounce"](https://www.arduino.cc/en/Tutorial/Debounce) in the switch contacts, resulting in false readings unless something is done to debounce the switches. The debouncing can be done in hardware or software. In this project, I debounced in software.

# Dimming curve
The naive approach to dimming is to vary the PWM duty cycle of your lights linearly for each click of the encoder. The problem with this approach is that human perception of brightness does not vary linearly with luminance. I initially tried to derive a dimming curve using

    duty = (2^x) - 1

where x is scaled in a suitable fashion to yield a 100% duty at the high end.  In 8-bit PWM, this curve is not bad. But it changes depending on what the maximum duty is! For example, if you are using 8-bit PWM, the maximum duty is 255, and the midpoint dimming is 15/255, or about 6%; but with 16-bit PWM, the maximum duty is 65,535, and the midpoint is 255, yielding a duty of less than a half percent! A formula that yields different results depending on the units used is not a great idea.

The correct approach is to rely on a 1931 study of human perception of brightness. This study, by the International Commission on Illumination (abbreviated CIE, from the French, "Commission Internationale de l´Eclairage"), concludes that one can model the desired results using two formulas - one with a shallow slope for the bottom 8 percent of the brightness range, and a cubic equation that covers the rest of the curve. The 18% gray card used by photographers for metering is the result of this study (18% luminance ~= 50% perceived brightness).  

The terminology of CIE 1931:
* L* (0-100): Perceived brightness.
* Y: Luminance, in whatever units make sense for your use.
* Yn: Luminance for the reference white value.

(In my project, Yn is the top PWM value (255 for 8-bit PWM), and Y is the PWM value for a given brightness level.)

Using this terminology, CIE 1931 provides two formulas.

For L* <= 8, 

    Y = L* / (8 / (6 / 29)^3) * Yn

For L* > 8, 

    Y = ((L* + 16) / 116)^3 * Yn

In the first formula, for low brightness, (8 / (6 / 29)^3) is approximately 903.3 (reported incorrectly across the internet as 902.3). (The first formula is a straight line from 0 to the Y value for L* = 8 with the second formula.)

I precalculate the values and code them into a lookup table. Because we only have 20 dimming values, this is simple to do instead of calculating these values using the formulas at runtime.

# 8-bit versus 16-bit PWM
The 8-bit PWM solution is pretty good. At 45% dimming or higher, the 8-bit values are within 1% of the formula-derived values, and within 5% for all values except at 5% dimming. At 5% dimming, the error is about 29%, which sounds bad, but in real life is actually fine.

I switched to 16-bit, and by setting the maximum duty (the duty rate at which the lights are on 100% of the time) at 63,236, I managed to drive error below 0.001% for all values (I determined the 63,236 value by programmatically determining the maximum error for the 20 dimming values for every possible maximum duty between 1 and 65,535). Comparing the 16-bit setup to the 8-bit setup side-by-side, I noticed no difference. Using 16-bit PWM results in less readable, portable code, so probably isn't worth it.

# PIND register reads for encoder
The code reads the encoder using [PIND](https://www.arduino.cc/en/Reference/PortManipulation), which (like 16-bit PWM) makes things less readable and portable. (But it's so darn clever!) 

For my purposes, I probably could read the two encoder pins with digitalRead() without creating a problem, because my main loop likely would still run more than fast enough, given the speed at which one can reasonably spin a rotary encoder. At this point, my code works, and my kids like the dimmers on their bed lights (which is the need that led to this project). So rewriting the code to avoid the PIND usage is not high on my priority list.
