Welcome to the final-digital-signal-processor wiki! 

**LAB NOTEBOOK:**

Trevor:Ok I added the plan a few days ago in a different folder. 
I am also now adding 5 or so signal manipulations and graphs for you guys to look at and get ideas from. 

Trevor:I recently uploaded all effects that have been assigned to me. This is the chorus modulation, Tremelo, various distortions, and mathematical distortions. I will be working on another extra effect using fourier series.

Fortune: Alright, so the integration between what we have written in Python and the software that the Raspberry Pi is now totally and 100 per cent complete. So long as the output is an array-like object (float or otherwise) and spit out as a waveform, it can be wrapped into the Raspberry Pi and exported as an audio file. We now have a writeable input function using our Python code!

Fortune: The Problem of real-time processing has been largely addressed. Prior to this, it was nearly impossible to get adequate results from the pure-python code when trying to make something that could read and write signals in real time. Now however, by using the Raspberry Pi as a wrapper for the python code, the Pi's processor can shoulder much of the burden and can process signals in real time.
There IS still some depreciation of fidelity, but that's largely due to hardware/equipment limitations and unoptimised code. While the Pi is cool, it still doesn't have an extremely powerful processor; the cable are old, the microphones I've been using are off-brand, and the python code is probably far from optimal. The last thing could also explain the slight delay from the poor integration from the python code into PD.

Hugo: Oh shit, I forgot to write in here... Um, yeah there's a collection of base functions and a compiled "slider" for averaging a few of the wave types (sine, saw, and square) with another version that includes phase shifting capabilities (improperly labeled as delays, because I am good at words).

Trevor:I uploaded the effect that turns images into wave forms using Fourier transforms. The poster is on google docs also.