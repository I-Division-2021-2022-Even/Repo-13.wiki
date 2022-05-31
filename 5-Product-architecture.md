###  Pugh chart



Design Objectives | Weights | Design 1 | Design 2 | Design 3 | Design 4 | Design 5 | 
| -- | -- | -- | -- | -- | -- | -- | 
| Store things| 6 | datum | + | + | 0 | 0 | 
| Indication | 8 | datum | + | + | + | + |  
| Solve the puzzle | 9 | datum | - | ++ | - | - |     
| Open the box | 7 | datum | 0 | + | + | - |     
| Cost | 5 | datum | + | 0 | + | + | 
| Score(+) |   | 0 | 19 | 39 | 20 | 20 |   
| Score (-) |   | 0 | -9 | 0 | -9 | -16 |    
| Total |   | 0 | 10 | 39 | 11 | 4 |
  









###  5.1  Justification for scores given




|DESIGN|OBJECTIVE|SCORE ALLOCATED|JUSTIFICATION FOR THE GIVEN SCORE|
|------|---------|---------------|---------------------------------|
|1.|Store things in the box|0|datum|
||Indication|0|datum|
||Solve the puzzle|0|datum|
||Open the box|0|datum|
||Cost|0|datum|				
|2|Store things in the box|6|comparatively has more space than datum|
||Indication|8|has the provision to indicate the switch|
||Solve the box|-9|comparatively easy to solve the puzzle|
||Open the box|0|same as that of datum|
||Cost|5|affordable|
|3|Store things in the box|6|comparatively has more space than datum|
||Indication|8|has better indication than datum|
||Solve the puzzle|18|bit tough to solve the puzzle to open the box|
||Open the box|7|has a better mechanism|
||Cost|0|same as that of datum|
|4|Store things in the box|0|same as that of datum|
||Indication|8|easy to install compared to the datum|
||Solve the puzzle|-9|easy to solve|
||Open the box|7|has the better opening mechanism|
||Cost|5|affordable|
|5|Store things in the box|0|same as that of the datum|
||Indication|0|same as that of datum|
||Solve the puzzle|-9|easy to solve|
||Open the box|7|has a better opening mechanism|
||Cost|5|cheaper than datum|



### 5.2  Selected design






![image](https://user-images.githubusercontent.com/105268310/170973993-3fb1a476-eb01-4983-a39c-cff7847bb86f.png)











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
