# Filtering
- 2 sources of sensor noise
	- Motor vibrations -> Dynamic notch filter
	- Random noise -> Low pass filter
		- Drone actual frequencies are 0 to 80Hz
		- Y_t = Y_t-1 + a(X_t - Y_t-1)
		- a = 1 - e^/(-2 pi f deltaT)
- More filter = more delay	
	- So you want to use the least amount of filtering.
- Filter for the D term, but not the I and P terms.
	- No filtering on D can cause amplified vibrations causing hot or burnt out motors.

## links
- https://www.dsprelated.com/showarticle/182.php
- https://www.dsprelated.com/showarticle/1337.php
- https://gaoguobin.github.io/2022/01/22/first-order-digital-low-pass-filter/
- https://oscarliang.com/betaflight-filtering/#Low-Pass-Filters