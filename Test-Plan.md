 
# 1.	INTRODUCTION
## 1.1 	Version Control
		
| Version No  | Description of Changes | Date |
| ------------- | ------------- | ------------- |
| 1.0 | First Version | April 15, 2021|
		
		

## 1.2 	Overview
In this test plan document the features of an adaptive music player called MyFm will be tested.
## 1.3 	Scope
This test plan document aims to include the test cases that we are completing currently.  

## 1.4 	Terminology

Acronym	Definition
| Acronym | Definition |
| ------------- | ------------- |
| UI | User Interface|

	
	
	

# 2.	FEATURES TO BE TESTED
## 2.1 	Login (LG) 
Logging into the system by entering username and password fields is required to be able to use the application. 
## 2.2 	Register (RG) 
Users need to be able to added to the system by registering them in order for them to be able to use the system.
## 2.3 	Update Account (UA)
When users wish to, they can update their account information.



## 3.	FEATURES NOT TO BE TESTED
The system will not be tested on devices running operating systems other than Android because of availability.
# 4.	ITEM PASS/FAIL CRITERIA
## 4.1 	Exit Criteria
* 	100% of the test cases are executed
* 	95% of the test cases passed
* 	All High and Medium Priority test cases passed
# 5.	References
* [1] 	[Online]. Available: https://github.com/CankayaUniversity/ceng-407-408-2020-2021-MyFM-Adaptive-music-player-with-personalized-playlist-generation/wiki/Software-Requirements-Specification.
* [2] 	"MyFmSDD," [Online]. Available: https://github.com/CankayaUniversity/ceng-407-408-2020-2021-MyFM-Adaptive-music-player-with-personalized-playlist-generation/wiki/Software-Design-Document.



 
# 6.	TEST DESIGN SPECIFICATIONS
## 6.1 	Login (LG)
### 6.1.1 Test Cases
| TC ID  | Requirements	| Priority | Scenario Description
| ------------- | ------------- | ------------- | ------------- |
| LG.01 |   | H | Enter a valid email and password  |
| LG.02  |   | H  | Enter a valid email and wrong/blank password|
			
			

			












## 6.2 	Register (RG)
### 6.2.1 Test Cases
| TC ID  | Requirements	| Priority | Scenario Description
| ------------- | ------------- | ------------- | ------------- |
| RG.01 |   | H | Enter an existing valid email and password  |
| RG.02  |   | H  | Enter a non-existing/wrong/blank email and password|
			
			

			

## 6.3 	Update Account (UA)
### 6.3.1 Test Cases
| TC ID  | Requirements	| Priority | Scenario Description
| ------------- | ------------- | ------------- | ------------- |
| UA.01 |   | H | Enter a valid email and password |

## 6.4 Add Playlist (AP)
### 6.4.1 Test Cases
| TC ID  | Requirements	| Priority | Scenario Description
| ------------- | ------------- | ------------- | ------------- |
| AP.01 |   | M | Click create and enter a non-empty name |
| AP.02 |   | M | Click create and enter an empty name  |

## 6.5 Search Song (SS)
### 6.5.1 Test Cases
| TC ID  | Requirements	| Priority | Scenario Description
| ------------- | ------------- | ------------- | ------------- |
| SS.01 |   | H | Search by entering a non-empty song/artist|
| SS.02 |   | H | Search by entering an empty song/artist|

