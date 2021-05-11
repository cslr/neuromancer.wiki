Here are numbers that show that Neuromancer software functions correctly. The EEG device used was Interaxon Muse and muse-io.exe was used to send data using OSC protocol. (`muse-io.exe --osc.udp://localhost:4545`)

First, I downloaded Airstream's Electra song from youtube and measured how it affects to EEG values. The song was very relaxing in tests by a group of scientists.

Then I measured how approx 50 pictures of nature and city scenes change EEG values. (> 200 measurements per picture) and learnt (optimize) how each picture changes EEG.

Finally, I executed program which showed pictures to reach the measured target EEG state (deepen effect of the song) and compared results to randomly chosen pictures.

## Results

The results show that errors are smaller with neural network selected pictures than when pictures are shown randomly.

> 48 entries (100% has a model). samples(avg): 249.44, samples(min): 206
> Average model (per element) error: 0.064712
> 
> TARGET: Program performance (average error): 0.1269. (0.25*stdev)
> 
> RANDOM: Program performance (average error): 0.1289. (random)
> 
> TARGET2: Program performance (average error): 0.1139. (0.5*stdev)
> 
> TARGET2: Program performance (average error): 0.1092. (0.5*stdev)
> 
> RANDOM: Program performance (average error): 0.1318.
> 
> TARGET3: Program performance (average error): 0.1073. (1.0*stdev)
> 
> TARGET3: Program performance (average error): 0.1085. (1.0*stdev)
> 
> RANDOM: Program performance (average error): 0.1273.
> 
> Mean RANDOM: 0,13 (N=3)
> Mean TARGET: 0,11 (N=5)

Errors are approximately **18%** smaller when pictures are selected using the AI code than when random pictures are chosen. This means by showing pictures EEG is **18%** closer to target EEG than when pictures are not shown.