# Motor sizing

* We will be using one DC motor to rotate the rollers
* We will be using the formula-
                               T=FD/2n
                   where,      F is mg*coff. of friction
                               D is diameter in m
                               m is in kg
                               n=0.9


                   T=(0.4*2*9.81*0.3)/(2*0.9)
                    =1.308N-m

Therefore, motor required for rollers to rotate is 100 rpm.


# Adapter sizing

* for one DC motor; 18 V , 2A adapter is required

### Adapter sizing components used

|Sr.No.|Components|Capacity|Quantity|
|-|-|-|-|
|1|Arduino|5V,100mA|1|
|2|DC motor|5V,650mA|1|
|3|Led|5V,30 mA|2|

Total Rating
|Voltage rating|Current Rating|
|-|-|
|5V|650mA|

Applying factor of supply
|Voltage Rating|Current Rating|
|-|-|
|5V|750mA|
 