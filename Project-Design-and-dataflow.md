# Data Flow
The full project flowchart pdf version can be found here: https://github.com/zareef8/Group_J_PARKING_LOT_MANGEMENT_SYSTEM/blob/Master/Docs/PakingLotFlowChart.pdf

The program is divided into two distinct sections based on users, these users being the Admin and the Clients. 
## Admin Side
![newadmin](https://user-images.githubusercontent.com/71241275/102710772-9a7d0b80-4282-11eb-9c6b-1450f4c95d77.jpg)
                                                    Fig. Snippet of the flowchart showing the admin side

Starting with the Admin side, the program will first prompt the user to input a string-based password. Should the password be accepted, the user will move on to the next set of options, otherwise they will be informed that the password was incorrect and can try again. Once passed the password prompt, the Admin will have access to a number of options concerning viewing or editing data related to the parking lot.
These options include:
- Displaying the profiles of the drivers of each car currently parked in the lot.
- Displaying the profiles of every driver that has ever used the parking lot.
- Displaying the profiles of all drivers that have registered a specific vehicle license plate number in their profile.
- Deleting all data which was stored.
- Editing the Blacklist which includes:
o Viewing all vehicles that are blacklisted from the lot.
o Adding a vehicle to the blacklist by inputting a license plate number.
o Removing a vehicle from the blacklist.
-Viewing reports like: Average time of park, Standard deviation and vehicles parked in the last 30 days.
## Client Side

![newclient](https://user-images.githubusercontent.com/71241275/102710779-a799fa80-4282-11eb-8663-7530f45f41cf.jpg)


The client side of the application allows users to enter and exit themselves from the parking lot, as well as buy passes. The general flow is as follows. The client is given the option to either enter a vehicle, exit a vehicle, display the number of available spots, or buy a pass. If they wish to enter a vehicle, there is a check to see if the parking lot has any available space. If not, they are told that the parking lot is currently full and cannot enter. If there is space available, then they are asked for their name and the license plate number of their vehicle. If the vehicle is blacklisted, then entry is again denied. When a vehicle is entered the system time is saved for that vehicle which is its entry time.

When exiting a vehicle from the parking lot, the vehicle license plate number is requested. If there does not exist a parking profile which contains this vehicle, the client is notified that no such vehicle was found and is returned to the main menu. If there exists a parking profile with this vehicle then the customer is allowed to exit but before that there is a check to confirm if the customer had a pass or not, in order to calculate their payment. The exit time is also stored and the time difference in hours between entry and exit is calculated using system time functions and based on an hourly rate the final payment due is calculated for the customer. 

For a particular customer these information are stored :
* Name
* License Plate
* Status ("Parked" or "Departed")
* Entry time
* Exit time
* Total time
* Price paid
* Black listed
* Monthly pass

All information is saved in a text file when the "exit" option is chosen in the main menu which saves the information and closes the program.
The next time the program is opened all the saved information in the text file is loaded back to the program again for further use. 
## If the program is closed in another way other than pressing the "exit" option no information will be saved!
