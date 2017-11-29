**Welcome to the vCNN wiki!**

Ok, this is quite trivial, but maybe new, given that CNN is so new.
So ... what have I done?
I have calculated the variance and used this in combination with CNN.
Have you heard of this before?
I rank the top variants with my quick ranking algorithm.
It's an algorithmic complement to CNN.

Only that method is enough as a primitive computer vision.
Thus computer vision without neural networks.
Because a robot can then distinguish borders, corners, lines and locate or at least avoid collisions.

Convolution means that a filter moves across the image.
If the filter is 10x10 and the image is 100x100 then it means 90x90 positions the filter will apply.
Thus, 8100 positions.
What I've done instead is to rank the 100 most interesting positions.
With the exception of the ranking algorithm driving time, which is short, only max is made once per input.
In my sample code, which is somewhat narrow ai, my code 8100/100 = 81gr is faster than the standard 
CNN.
Do not know if it also works for deeper neural networks, but why wouldn't it.
Number of top variances is one of the hyper parameters.
So I can have, for example, 500 top variances.
There may be many positions in an image that is so uninteresting.
So  I can't imagine my method not being faster / more efficient.
I can imagine there are many applications, if not all, where vCNN is more efficient.