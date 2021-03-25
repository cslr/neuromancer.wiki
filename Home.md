The name of the software Neuromancer is reference to Gibson's famous book Neuromancer and inspired by psychiatry which don't want to heal or innovate treatments that are not harmful.

The software shows stimulation (pictures) and measures averaged changes to EEG. It then computes neural network machine learning model and uses it to choose stimulus which is more likely to cause a wanted target EEG state (only power spectrum values as cheap customer EEGs have only few channnels). Anyway, this allows dynamic stimulation of nervous system based on its temporal state where in psychiatry manipulations are always static and don't change/respond quickly to the current state of the nervous system.

In practice this rather straightforward simple implementation manages to choose pictures that are likely to push a nervous system to some simple target state but in practice the methods are not sophisticated enough to steer/skillfully manipulate a nervous system state. The actual effects to CNS are then very small.

Tomas Ukkonen, M. Sc.

### Example video/picture stream

Here are examples of generated picture stream (pushes toward same state as an EEG response to music) which should cause relaxedness (https://youtu.be/oPFCxLSF6XI):

[![Example 1 video](https://img.youtube.com/vi/oPFCxLSF6XI/0.jpg)](https://www.youtube.com/watch?v=oPFCxLSF6XI)

[![Example 2 video](https://img.youtube.com/vi/xSnEEur2t4o/0.jpg)](https://youtu.be/xSnEEur2t4o)


## OLD NOTES (MISC IDEAS FROM 2016)

### Quick notes:

* additional stimulus methods: computer controlled electroacupuncture, computer controlled TENS/EMS, software synths (VST doesn't seem to support setting of the parameters)
* do spectral analysis of signals (FFT) - resonanz-engine has initial code
* source of pictures: http://healingphotoart.org/

### MaxImpact

Maximization of impact caused by stimulus (neuromarketing) probably makes sense (preprocessing step for Resonanz objects). You cause slight modifications to pictures, words and sounds in order to maximize the effect. You then only use maximum response stimulus objects within Resonanz.

* pictures: **FIR FFT filtering (parameterized gabor, GA-selected/found FIR for the image that causes the largest response)**, color histogram modifications (parameterized) etc.
* sounds: EQ filtering (parameterized, GA-selected/found EQs for the sound)
* words: choose font, mispelling, adding or deleting of extra letters, color of letters, uppercasing or lowercasing the letters etc.
* sentences: you need NPL and replace words with synonyms or restructure the sentence without changing the meaning. Adding of extra words that do not cause major changes in meaning etc.

So the program cycles through the variations of a single target object and finds the modifications that maximizes the response. In between pictures/objects are as neutral as possible (random noise, blank screen etc).

For sounds and pictures you can directly store and use the maximum response object. For words you store also the new keyword and its font.

TODO: do this later. I think this will only cause MINOR or MINIMUM changes to responses in 90% of the cases.

### FM Synthesis

The initial sound synthesis mechanism will be basic FM synthesis because the number of the parameters can be kept at the minimum. (Later experiment with traditional brainwave entraintment sound synthesis techniques and better sound synthesis techniques etc).

THEORETICAL 

(worth implementing/possible? what is the status of the state of the art non-linear ICA theory? overfitting is extremely serious problem as there are infinite many solutions)

Unfortunately, FM synthesis sound generation has bad parameterization of the sounds which is highly non-linear. For this reason, database of good FM synthesis sounds will be collected from publickly known sources and non-linear ICA will be implemented (possible/difficulty?) and tested to find mapping that maps sound synthesis parameter coordinate system into linear one that can be searched much more easily for brainwave stimulation capabilities (maps FM parameters into linear coordinate system of "good" sounds). (how much does overfitting matter if we have lots of examples that we know have little error?)

(ALGOS library currently has not-fully tested linear-ICA code which needs to be properly tested and generalized into non-linear ICA code.)

This mapping mechanism to find good parameterization of "control" variables from sound synthesis examples of good sounds will be used later with other sound synthesis methods too in order to keep search space as linear and easily searchable as possible.

For more information, read: http://research.ics.aalto.fi/ica/nonlinearica/Lappalainen00.pdf.

IMPORTANT: non-linear PCA code exists as GPLed MATLAB code. Initially test how well idea can be work using Octave and only then implement in C++. Easier solution than ICA could be maybe just train classifier (are there good free SVM codes?) and classify for good and bad sounds. Generate sound parameters randomly and just drop sounds that are classified to be noise or otherwise bad.

One source of sound parameters can be Buzz tracker although it sound synthesis codes are typically closed source. The sound parameter files can be easily reverse engineered and if sound generation mechanism is known it can be reimplemented using C++. Another good source of sound synthesis codes and parameters might be Psycle as well as already existing open source brainwave entraintment software (but the sound synthesis methods they use are not that good?)

Addition: actually, one could try to initially just try to find "pleasant" sounds by randomly sampling FM parameter space and then recording the nervous system response. These pleasant sounds can be then be starting point for the non-linear ICA to reduce search space to parameters that make sense. (Note that because the number of parameters is very low in FM synthesis you cannot just do PCA/ICA style linear dimensionality reduction and expect to get some useful results.) At least this works well with Emotiv EPOC headset where you can get very different Affectiv scores when you are hearing "good" sound instead of random noise. Only problem is that 90% of the randomly chosen FM parameters lead to noise.

Actually non linear ICA could be approximated or implemented by simply diagonolizing "higher order correlation" terms in E{g(x)g(x)^t} matrix where pseudo-g(x) = x + x^3 + x^5 + x^7 .. , a non-linearity where E{g(x)} = 0 and g(-x) = -g(x) and is a sign preserving function (important!).

The solution will be then h(x) = g^-1( W * g(x) ) where W will be a matrix that diagonalizes E{g(x)g(x)^t} matrix (linear-ICA) and causes "higher order moments" to have zero correlation E{g(x_i)g(x_j)} = E{g(x_i)}E{g(x_j)}. [+ initially whiten the data using standard PCA, note that PCA condition may NOT be preserved which is INCORRECT and h(x)/g(x) must be chosen to preserve PCA condition too]

Now because g(x) preserves sign this means that the terms cannot that easily cancel each other. Especially for the same x_i dimension (g(x_i)*g(x_i) is always positive, however, g(x_i)*g(x_j) is not always positive but has same sign as x_i*x_j in basic covariance matrix data)

g(x_i) = pseudo-g(x_i) * w(x_i)

w(x) = 0.5( p(x) + p(-x) ) / p(x)

and w(x) will be used to weighten g(x) so that E{g(x)} will be zero for each dimension (estimate p(x_i) from the data for each dimension and use it, this is only 1d-problem). 

INCORRECT: w(x) will make g(x) something else than strictly non-decreasing function and we cannot always have inverse. Instead, is it possible to solve positive coefficients for g(x)'s x^(2k+1) terms so that the mean E{g(x)} will be zero.

Think about this idea further, the g(x) should be chosen extremely wisely (and be function of p(x)!) so that diagonalization of the matrix leads to good results (removes all higher order correlations from the data, E{f(x)f(x)} = E{f(x)}E{f(x)} for ANY function f(x) and we have independence).

NOTE1: could this be done in layers so that you get more and more independent like components by removing more and more different possible E{x_i^k * x_j^l} style correlations from the data without reintroducing more correlations by using different non-linearities.

NOTE2: how g(x) should be restricted and chosen to get "good" non-linear ICA that do generalizes well enough. (Is it possible to set prior for g(x) weights [limit gradient, function complexity somewhat by restricting w-parameter prior] and then use some kind of bayesian inference to calculate p(w|data) = p(w | E{g(x)} = 0 and E{h(x)h(x)^t] = I) where w are weights for g(x) terms or something..)

So the solution w (of g(x) for PCA data) must have:

E{g(x)} = 0 (zero preserving, function of p(x))
E{h(x)h(x)^t} = I ("ICA" solution h(x) preserves basic PCA condition)

p(w_i) ~ Exp(-||i||), exponential decay of weight parameter values 
                      (restrict higher order weights) [regularization]

DO WE NEED MORE CONDITIONS TO GET PROPER SOLUTIONS?

This will mean the Taylor-series function approximation of g(x) will be rather simple as setting w_i close to 0 when i is large is important. 

This problem is NOT mathematically NICE. But optimization could maybe use good genetic algorithms or something to try to find (overfitting) solution [modify error terms to prevent overfitting].

If you use heuristic solution like GA then restrictions on g(x) could be maybe further relaxed/changed as we are not looking for mathematically nice solution.

Still, the error function for GA-optimization in order to solve g(x) must be smartly chosen in order for resulting g(x) to make sense and have mathematically well-defined properties. Also note that since g_i(x_i) functions are 1d-functions the number of parameters do not explode. Still GA-optimization is not maybe very good model as crossover function do not make much sense without extra changes. Even a better approach could be maybe not to use w_i terms but directly define discrete functions g_i[x_i] (vectors) that are used to define g_i(x) functions with enough accuracy (use hermite splines or something to interpolate between values). If the variance of the data is limited then g_i[x_i] can contain for example 25 samples per unit and total of 75+75=150 samples for [-3,3] range and total of 150*D samples per GA-vector which is still O(D) and scales to high dimensions.

Only problem with this approach is that g(x) can now become arbitrary complex function so some extra error terms are needed to keep derivates of g_i(x) small enough (solve for continuous functions). Also strictly non-decreasing property of g_i(x) can be tested and some heuristical error function written to keep g_i(x) "nice" (more "bayesian prior" restrictions on the possible solutions).
