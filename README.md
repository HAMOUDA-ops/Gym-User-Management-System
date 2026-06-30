1. Handling Invalid User Inputs without Crashing
The Challenge: When adding a new member if the user entered invalid data (such as numbers in the name fields) the function would display an error and return prematurely. Because this function was appended directly to the list (joint.append(add_user())) a None value was accidentally stored in the database causing crashes during later display operations.
The Solution: Input validation was integrated directly inside the input prompts using methods like .isalpha() .lower() and .strip(). Error messages were displayed immediately to prevent incomplete objects from being generated or added to the database.
2. Eliminating Redundant None Outputs in Terminal
The Challenge: The member details method (desply_Joint) was designed to print data directly to the console instead of returning a string. Wrapping this method inside another print() statement (e.g. print(i.desply_Joint())) resulted in the data displaying correctly followed by an unintended None text output on the screen.
The Solution: The logic was adjusted to call the method directly (i.desply_Joint()) rather than passing it into an extra print function successfully cleaning up the terminal output interface.
3. Mitigating Unique ID Collision
The Challenge: Member identification codes were generated using a simple random integer generator (random.randint(1, 999)). As the number of registered gym members grew the mathematical probability of assigning duplicate IDs to completely different members increased significantly.
The Solution: Range constraints were established to prevent completely invalid IDs and search functionality was added to accurately verify if an ID exists within the local tracking array (joint).
4. Refining Terminal Screen Flow and Timing
The Challenge: To make the text interface readable time.sleep() and os.system('clear') functions were introduced. However placing multiple consecutive delay functions inside iterative loops caused the application to freeze for 9 seconds per member making data comparison inefficient.
The Solution: The positioning of the screen-clearing and waiting mechanisms was re-structured balancing user reading speed with smooth menu navigation.
5. Implementing Single-Result vs. Multi-Result Search Logic
The Challenge: Searching for a member by a unique identifier (like Name or ID) requires the loop to terminate immediately after finding a match. Conversely searching by membership status (Active/Inactive) requires displaying multiple matching records simultaneously without stopping early.
The Solution: Distinct algorithmic paths were created: break statements were utilized for unique single-value searches (ID and Name) while a boolean tracking flag (found = True) was implemented for multi-value status searches to safely iterate through the entire list without pre-mature exits.
