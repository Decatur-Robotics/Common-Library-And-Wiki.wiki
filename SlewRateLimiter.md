# SlewRateLimiter
***
**Constructor** : `SlewRateLimiter(double rateOfChangeLimit)`<br>
<br>
### Usage
The slew rate limiter is a filter that limits the rate-of-change of the control input directly by capping the maximum rate-of-change of the signal.<br>
In simple _Renato English™_, it's a cap for the maximum rate of change of the signal.
### Methods
`SlewRateLimiter#calculate` - Calculates and returns the filtered output from the most recent input<br>