**# 6.1 Motor sizing**

**1) For Conveyer belt:**
  
 F=mg(coefficient of static friction)


Where,
  F = horizontal force
  m = mass of body +mass of load
  g = 9.8 m/s2
 
 
 F = (1.5+0.005)9.8(0.4)
   = 5.8996 N

 T(load) = (FD)/2*0.9
         = 3.2755 kg-cm

 T(total) = 3.2755*FOS
          = 3.2755*1.5
          = 4.916 kg-cm

 Hence, from specification table , we have 30rpm for 4.916 kg-cm of torque.
 Hence, we require 30rpm  at 12v,of DC geared motor for conveyer belt.

**2) For Crusher:**

  T(load) = (mg*D)/2
          = ((1.5+0.01)*9.8*1)/2
          = 7.399 kg-cm


 T = torque
 D = Diameter of pulley


 T(total) = 7.399*FOS

 FOS= Factor Of Safety
         
  T(total) = 11.09 kg-cm

 Hence, from specification table , we have 10rpm for 11.09 kg-cm of torque.
 Hence, we require 10rpm  at 12v,of DC geared motor for Crusher.

**3) Mechanical arm**

 For our project a servo motor of 5v,650 mA is used.


**Batter Sizing**

|SL No| Components |Capacity| Quantity| Total capacity|
|-----|------------|--------|---------|---------------|
|1| DC geared motor| 12v ,300mA| 2| 600mA|
|2| Servo motor| 5v, 650mA| 1| 650mA|
|3| Arduino Uno | 5v, 100mA| 1| 100mA|
|4| LED| 5v, 20mA| 3| 60mA|
|5| Ultrasonic sensor| 5v, 6mA| 1| 6mA|

**Total Rating:**

|Voltage Rating| Current Rating|
|--------------|---------------|
| 12v| 600mA|
|5v| 776mA|

**Applying Factor Of Safety = 1.2 ;**

|Voltage rating| Current Rating|
|--------------|---------------|
|12v| 720mA|
|5v| 931.2mA|

Hence, an adapter of 12v, 1A and a battery of 5v, 3.6Ah is required.









