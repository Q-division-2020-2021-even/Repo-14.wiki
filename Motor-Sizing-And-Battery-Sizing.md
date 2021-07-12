## Motor Sizing
|SL.NO|OBJECT|MASS(in kg)|AREA(in mm^2)|VOLUME(in mm^3)|
|-----|------|----|----|------|
|1|Crank 1|0.236|31962.389|87257.013|
|2|Crank 2|0.376|43457.699|139120.354|
|3|Wiper|2.680|257767.252|2881260.42|
|4|Submersible Pump|0.025|5197.956|18820.188|
|5|Cleansing solution container|0.486|121637.555|60753.603|
|6|Bottle Clamp|0.205|3513.40|117.80|

**Total mass of the slider crank(m) = 4.008 kg**

Torque= total mass X radius

      Torque = m X r

             = 4.008 kg X 1.0 cm

             =4.008 kg cm

**Therefore, 1 DC Motor of 30 rpm is required.**

***

## Battery Sizing
|SL.NO|OBJECT|QUANTITY|VOLTAGE|CURRENT|
|-----|------|--------|-------|-------|
|1.|DC Motor|1|12V|300mA|
|2.|Arduino UNO|1|5V|100mA|

Factor Of Safety(FOS)=1.2
***


**The total power required**:-

* 12V-300mA 

* 5V-100mA 

***

**Power Specifications**:-

* 12V -> 300mA X FOS = 300 X 1.2

  =>12V-360mA

* 5V -> 100mA X FOS = 100 X 1.2 

  =>5V-120mA
***
**Adapter Specifications**:-
* 12V - 0.5A
* 5V - 1A 

***
**Battery Runtime = 8 hr**

**Battery Specifications**:-
* 12V - 2.88Ah
* 5V - 0.96 Ah







