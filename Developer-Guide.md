# File structure and organization
The files are structured as follows:


To understand the flow of data and the design of the project please visit the Project Design and data flow page: https://github.com/zareef8/Group_J_PARKING_LOT_MANGEMENT_SYSTEM/wiki/Project-Design-and-dataflow

# Functions implemented

* bool validateAdmin()
> The function returns true or false based on the password which was provided

* int TotalParked()
> The function will return the total number of vehicles currently parked in the lot.

* int TotalVehicles()
> The function will return the total number of vehicles which entered the parking lot.

* void printAll()
> The function prints the information for all the vehicles which entered the parking lot.

* int ArrivalOfVehicle()
>  Function is used when a vehicle enters the parking lot. It returns 1 upon successful entrance or returns 0 otherwise.

* int DepartureOFVehicle()
> Function is used when a vehicle is exiting the parking lot. It returns 1 upon successful exit or return 0 otherwise.

* int closingParkingLot()
> Function is used when closing the parking lot. All parked vehicles are departed and the information is saved in a text file. The function returns 1 if > there were cars parked while closing. If the parking lot was already empty it returns 0.

* int AddMonthlyPass()
> The function is used when a customer wants to buy a pass. It returns 1 if the pass was successfully activated otherwise it returns 0.

* int AddToBlackList()
>The function is used to add a vehicle to the blacklist. If the vehicle is successfully added to the black list, it returns 1 otherwise it returns 0.

* int RemoveFromBlackList()
> The function is used to remove a vehicle from the blacklist. Returns 1 if successfully removed or returns 0 otherwise.

* void printAllBlacklisted()
> The function prints all vehicles which are added to the blacklist 

* void printAllParked()
> 

* int SearchByLicensePlate()

* int loadFromFile()

* int saveIntoFile()

* double averageParkTime()

* int sd()

* int test_past30Days()

* void Admin_menu()

* void Blacklist_menu() 

* void Reports_menu()

* void initial_menu()

* void Customer_menu()
