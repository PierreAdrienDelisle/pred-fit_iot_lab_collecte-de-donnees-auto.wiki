# Where to set it up

You can set your own monitoring profile on the Web UI of FIT IoT lab. After connecting to the website:
 - Access the testbed
 - Go to "My Ressources" -> "Monitoring Profile" -> "New Profile

# Parameters Needed
 We advice you to feed feed the following parameters to your profile:
- Architecture: m3
- Monitor: Radio
- Period: Any value between 1 and 20 ms

The period parameter is especially important. If you take any value over 20, it becomes really tough to get relevant data to analyse. The radio communications use wave periods of around a few µs. If you get a period that is too high, you will only get the same value: -91dBm, which means you got nothing.

However, a value that is too little makes the data size explode. You can get more that 500Mo for a single minute of data collecting. 

Our advice would be to use a value of 20ms


# How to use
Whenever submitting a new experiment with your monitoring profile, after it is done, you can get the results on your ssh frontend under ~/.ssh/last or ~/.ssh/[id-of-experiment]. There under radio, you can find your data.