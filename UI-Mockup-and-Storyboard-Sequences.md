![User Interface Mockups](https://user-images.githubusercontent.com/71724218/153740666-4c7fefb6-cd3c-49b2-b8ac-f1bdf25ec64a.png "UI")

On the first page, we have three buttons for the user to choose from. The local user doesn't need the scan function to log in(note this case only happens when the user has already logged in once on this device). Otherwise, the user will click the foreign player and scan his or her QR code. When the owner button is clicked, he or she will be directed to the scanning page and log in via the special username and password.

The second page is there only for the owner to log into the game with owner access using the special username and password.  

For the Third page, we will list the users’ username, contact information, status QR code, another QR code for login, as well as some detailed stats like highest, lowest score, etc.

For the fourth page, we will have a button at the right up corner, the user will be directed to the scanning page once this button is clicked. Following that, we have the list of game QR codes that the user has scanned. At the button left of the page, the button named “detail” will redirect the user to the 5th page, where detail stats of a QR code are displayed. The deleting button allows the user to delete whatever game QR codes they scanned. The profile button allows the user to go to the second page.

For the 5th page, the user will see the current image from the camera in the giant square in the middle of the screen. Right below that, we have a window asking for the user permission. 

For the 6th page, the details of a specific QR code. The first Listview is the list of all the players that scanned this QR code, the second Listview is showing the player’s comment (N/A if the user doesn’t comment) and other players’ comments shown as well. The button is connected to the fragment for adding comments. And the graph at the left end corner is the picture of QR code.

For the 7th page, the Leader board is shown three buttons on the top. After clicking the different buttons, it would show the ranking for the highest scoring unique QR code of each player, the ranking for the total number of QR codes scanned and the ranking for a total sum of scores of QR codes scanned.

For the 8th page, the owner platform will show two scrolled Listview. One of them is the list of all the players in the game, and another one is for all the QR codes in the database that have been scanned by any players.

For the 9th page, there will be a widget to access the map, which shows all the QR code around the user in a certain distance.

For the 10th page, we displayed the detailed stats as well as user name and contact information of a specific user. This page is invoked only when one user scans the profile QR code of the user whose stats are to be shown.

For the 11th page, we will implement a textview and search the user by username function. 


<img width="441" alt="comment1" src="https://user-images.githubusercontent.com/97862947/153740700-1c2456a6-3a5f-42b4-b8f7-de23da592e10.png">
<img width="446" alt="comment2" src="https://user-images.githubusercontent.com/97862947/153740702-f206f2c3-32c3-41fd-b7b0-8fc1c227587e.png">

![User Interface Mockups - Storyboard](https://user-images.githubusercontent.com/77315711/153740603-339be1c5-d58b-4d5a-868b-0ccb85bf8778.png "Story Board")