# File structure and organization
The files are structured as follows:

![directiryyy](https://user-images.githubusercontent.com/71241275/102732806-a95ad100-4309-11eb-9551-f4622550f91c.jpg)

* /bin is where the executables are stored and it also contains a data.txt file which is needed for the executable program
* /data contain the data.txt which is used by the functions
* /Docs contains the flowchart of the program
* /include has the header files
* /src contains all the source code for the functions used
* /test test folder everything required for testing: source file and sample data files 
* /Makefile contains the makefile which is needed to run the program
* /README.md has the readme file for this program


To understand the flow of data and the design of the project please visit the Project Design and data flow page: https://github.com/zareef8/Group_J_PARKING_LOT_MANGEMENT_SYSTEM/wiki/Project-Design-and-dataflow

# Functions implemented

* bool validateAdmin()
> The function returns true or false based on the password which was provided

* int TotalParked()
> The function will return the total number of vehicles currently parked in the lot.


* int TotalVehicles()
> The function will return the total number of vehicles which entered the parking lot.

* int printAll()
> The function prints the information for all the vehicles which entered the parking lot.
> returns 1 if successful, otherwise 0.

* int ArrivalOfVehicle()
>  Function is used when a vehicle enters the parking lot. It returns 1 upon successful entrance or returns 0 otherwise.

* int DepartureOFVehicle()
> Function is used when a vehicle is exiting the parking lot. It returns 1 upon successful exit or return 0 otherwise.

* int closingParkingLot()
> Function is used when closing the parking lot. All parked vehicles are departed and the information is saved in a text file. 
> The function returns 1 if there were cars parked while closing. If the parking lot was already empty it returns 0.

* int AddMonthlyPass()
> The function is used when a customer wants to buy a pass. It returns 1 if the pass was successfully activated otherwise it returns 0.

* int AddToBlackList()
>The function is used to add a vehicle to the blacklist. If the vehicle is successfully added to the black list, it returns 1 otherwise it returns 0.

* int RemoveFromBlackList()
> The function is used to remove a vehicle from the blacklist. Returns 1 if successfully removed or returns 0 otherwise.

* int printAllBlacklisted()
> The function prints all vehicles which are added to the blacklist 
> returns 1 if successful, otherwise 0.

* int printAllParked()
> This function will print all the vehicle information which is currently parked in the parking space
> returns 1 if successful, otherwise 0.

* int SearchByLicensePlate() 
> This will take the License plate number from User and Displays all entries for that Specific Vehicle
> If that matches the information from real-time entry and from the saved text file.
> The function returns 1 if the information is found otherwise it returns 0.

* int loadFromFile()
> This will load data from the Text file. Name of the text file is data.txt.
> if the file can not be opened then it will show Error! File not opened to let the user know
> The function will return 1 if the data could be loaded successfully otherwise
> if the file is not found it will return 0

* int saveIntoFile()
> It will save all the unsaved information to the data.txt file for future recall of the system
> If there is no information the it will show database is empty
> Will return 1 for a successful Save into data.txt otherwise it will return 0

* double averageParkTime()
> Calculate the total average time of park for all vehicles. Returns the average time of park

* int sd()
> Calculates the standard deviation of time of park for all vehicles and returns it.

* int test_past30Days()
> Displays information of all the vehicles parked in the last 30 days. returns 1 for a successful display otherwise returns 0.

* void menu()
> These are the menus which will be displayed in the program. The function just prints the menu options for the admin and client side.
