###  Pugh chart



Design Objectives | Weights | Design 1 | Design 2 | Design 3 | Design 4 | Design 5 | 
| -- | -- | -- | -- | -- | -- | -- | 
| Easy to carry | 6 | Datum | + | + | 0 | 0 | 
| semi-automated | 8 | Datum | + | + | + | + |  
| Solve the puzzle | 9 | Datum | - | ++ | - | - |     
| Open the box | 7 | Datum | 0 | + | + | - |     
| Cost | 5 | Datum | + | 0 | + | + | 
| Score(+) |   | 0 | 19 | 39 | 20 | 20 |   
| Score (-) |   | 0 | -9 | 0 | -9 | -16 |    
| Total |   | 0 | 10 | 39 | 11 | 4 |
  









###  5.1  Justification for scores given




|DESIGN|OBJECTIVE|SCORE ALLOCATED|JUSTIFICATION FOR THE GIVEN SCORE|
|------|---------|---------------|---------------------------------|
|1.|Store things in the box|0|Datum|
||Indication|0|Datum|
||Solve the puzzle|0|Datum|
||Open the box|0|Datum|
||Cost|0|Datum|				
|2|Store things in the box|6|Comparatively has more space than datum|
||Indication|8|Has the provision to indicate the switch|
||Solve the box|-9|Comparatively easy to solve the puzzle|
||Open the box|0|Same as that of datum|
||Cost|5|Affordable|
|3|Store things in the box|6|Comparatively has more space than datum|
||Indication|8|Has better indication than datum|
||Solve the puzzle|18|Bit tough to solve the puzzle to open the box|
||Open the box|7|Has a better mechanism|
||Cost|0|Same as that of datum|
|4|Store things in the box|0|Same as that of datum|
||Indication|8|Easy to install compared to the datum|
||Solve the puzzle|-9|Easy to solve|
||Open the box|7|Has the better opening mechanism|
||Cost|5|Affordable|
|5|Store things in the box|0|Same as that of the datum|
||Indication|0|Same as that of datum|
||Solve the puzzle|-9|Easy to solve|
||Open the box|7|Has a better opening mechanism|
||Cost|5|Cheaper than datum|



### 5.2  Selected design






![IMG20220602111708-03](https://user-images.githubusercontent.com/105439372/171676963-a8d1fe0e-8244-4aab-ae74-5f7218b1d0ce.jpeg)














###  5.3  Function clustering










<img width="760" alt="fn cluster" src="https://user-images.githubusercontent.com/105268310/170965860-da1a839b-0d02-4411-93f7-645fd73669f9.png">








### 5.4  Interaction between sub systems.


| Store things in the box | Solve the puzzle | Indication | Open the box |
|-------------------------|------------------|------------|--------------|
| Energy | -- | -- | -- |
| Data | -- | -- | -- |
| Material | √ | -- | √ | 


|Solve the puzzle | Store things in box | Indication | Open the box |
|-----------------|---------------------|------------|--------------|
| Energy | -- | -- | √ |
| Data | -- | √ | √ |
| Material | -- | -- | -- |

| Indication | Store things in box | Solve the puzzle | Open the box |
|------------|---------------------|------------------|--------------|
| Energy | -- | -- | -- |
| Data | -- | √ | √ |
| Material | -- | -- | -- |

| Open the box | Store things in box | Solve the puzzle | Indication |
|--------------|---------------------|------------------|------------|
| Energy | -- | √ | -- |
| Data | -- | √ | √ |
| Material | √ | -- | -- |
