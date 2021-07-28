
## 2A.1 Functions

**Table 2.1: Identified functions are**

|Sl.No|Functions|
|-----|---------|
|1.|Sense of cups|
|2.|Cup movement to crushing point|
|3.|pressure application|
|4.|revert to initial position|
|5.| Indication of Machine on/off|
|6.|Indication of Process completion|
|7.|Alarming of Displacement of cups|
|8.|Transferring of Cups to Bin|
|9.|Holding of cups at crushing point|
|10.|Stopping of cups at crushing point|







## 2B.1 Function tree




![tree](https://github.com/O-Division-2020-2021-Even/Repo-3/blob/main/Screenshot%20(150).png)


## 2B.2 Function Clustering

![](https://github.com/O-Division-2020-2021-Even/Repo-3/blob/main/Function%20clustering.jpeg)





## 2B.3 Subsystems

1.Holding of cups

2.Transferring

3.Crushing

4.Indication

## 2B.4 Subsystem Interactions:

1.Holding unit
|Holding Unit|Transferring unit|Crushing Unit|Indication|
|------------|-----------------|-------------|----------|
|Material|YES|YES|NO|
|Data|NO|YES|YES|NO|
|Energy|YES|YES|YES|

2.Transferring unit
|Transferring unit|Holding Unit|Crushing Unit|Indication|
|------------|-----------------|-------------|----------|
|Material|YES|YES|NO|
|Data|NO|YES|NO|YES|
|Space|YES|YES|YES|


3.Crushing unit
|Crushing Unit|Holding Unit|Transferring unit|Indication|
|------------|-----------------|-------------|----------|
|Material|YES|YES|NO|
|Data|YES|NO|YES|YES|
|Energy|YES|YES|No|

4.Indication unit
|Indication|Holding Unit|Transferring unit|Crushing Unit|
|------------|-----------------|-------------|----------|
|Material|NO|NO|NO|
|Data|NO|YES|YES|
|Energy|YES|YES|NO|


#  Morphological chart
## 2C.1 Morphological chart

![](https://github.com/O-Division-2020-2021-Even/Repo-3/blob/main/Morpho.jpeg)






