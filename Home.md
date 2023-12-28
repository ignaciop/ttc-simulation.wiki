# Running the simulation

### Follow these steps on the command line: `make sim && ./sim`

You can choose to run the simulation in debug mode (1) or full mode (any other digit).

Debug mode runs a series of small test cases, used just for checking the code during development. You can ignore this if you do not want to code your own version :D.

Full mode asks you to enter the simulated time in minutes you want (in real time, several seconds or minutes), and gathers all data about the train line over time in the **data.csv** file (_This file will be overwritten each time you rerun ./sim, so you might want to make some backups as you try different simulation times_).

You will see something like this in your terminal:

`68: [t5235] `

`69: || `

`70: || = (n = 128, avg = 0.6) VictoriaPark`

`71: || `

`72: || `

`73: [t5230] `

`74: || `

`75: [t5225] `

`76: || = (n = 374, avg = 2.2) Warden`

`77: || `

`78: || `

`79: || `

`80: || `

`81: || `

`82: [t5220] = (n = 69, avg = 0.0) Kennedy`

`---------- ANALYTICS --------`

`Simulated time elapsed (min): 6000 `

`Total number of passengers: 5091 `

`Average wait time of passengers (in min): 1.404832 `

`Total number of trains: 18 `

`Average distance between trains (in km): 3.764706`

_Note: inside plots folder, you will find several plots for a simulated time of 6000 min (from the saved file data6000.csv)._


***

You can also test the individual files:

`make test_passenger && ./test_passenger` (test cases for linked list of passengers)

`make test_train && ./test_train` (test cases for linked list of trains)

`make test_station && ./test_station` (test cases for double linked list of stations and passengers)

After the tests, you can type `make clean_passenger`, `make_clean_train` or `make_clean_station` to clean object and executable files respectively.


***

# Specifications 

Mostly transcripted from [http://www.cs.toronto.edu/~patitsas/cs190/lab3.html](http://www.cs.toronto.edu/~patitsas/cs190/lab3.html) and [http://www.cs.toronto.edu/~patitsas/cs190/lab4.html](http://www.cs.toronto.edu/~patitsas/cs190/lab4.html) with several modifications because I have rearranged files/functions to my liking).

## Part One: A Linked List of Passengers
The file **passenger.h** contains a struct passenger, which we will use to make linked lists of people waiting for trains. Each passenger has a value waiting, the number of minutes they have been waiting for their train.

The file **passenger.c** contains the implementation of the following functions:

1. `struct passenger* make_passenger()` -- this creates a new node of the linked list using malloc, and sets its waiting time to 0, and node->next to NULL. It returns a pointer to the new node.
2. `void print_passenger(struct passenger *node)` -- this prints the waiting time of a single passenger. print_passenger(NULL) should print "NULL". 
3. `void insert_passenger_after(struct passenger *node, struct passenger *new_node)` -- this inserts a new passenger, new_node, into the linked list, directly after the node "node". Assert that neither node nor new_node are NULL.     
4. `void print_passenger_list(struct passenger *first)` -- this prints the waiting times of every passenger in the linked list, beginning with first. Before printing waiting times, it should print "Waiting times: \n" to make things more clear when testing your code.
5. `void increment_passenger_list(struct passenger *first)` -- this increments each passenger's waiting time by one minute.
6. `int num_passengers(struct passenger *first)` -- this returns the total number of passengers in a linked list. If first is null, the total should be 0.
7. `double average_passenger_list(struct passenger *first)` -- returns the average waiting time of the passengers in the linked list starting with first. average_passenger_list(NULL) should return -1.
8. `void remove_first_passenger(struct passenger **node)` -- removes the first node of the linked list, setting *node to now point to what was the second node -- this preserves the rest of the linked list and frees the memory of the removed node. Assert that *node != NULL.
9. `void clear_passenger_list(struct passenger **first)` -- this removes all elements from the linked list that *first points to, freeing their memory. The actual node associated with first (**first) should be freed -- and the pointer to it (*first) set to NULL. Note that this takes in a pointer to a pointer!

The file **test_passenger.c** contains test cases for all of these functions.         
   
     
## Part Two: A Linked List of Trains

The file **train.h** contains a struct train, which we will use to make linked lists of trains. A train has an unique id number, position on the track (a nonnegative integer) and a pointer to the next train.

The file **train.c** contains the implementation of the following functions:

1. `struct train* make_train(int iden, int position)` -- this creates a new node of the linked list using malloc, and sets node->next to NULL. It returns a pointer to the new node.
2. `int contains_train_id(struct train *first, int value)` -- this returns 1 if any train in the linked list pointed to by first has the id number == value. Otherwise this returns 0. The argument *first refers to the first train in the linked list.
3. `void prepend_train(struct train **first, struct train *new_node)` -- this inserts a new train, new_node, at the front of the linked list. The value of *first should be new_node by the end of the method. Assert that nether *first nor new_node are NULL. Trains should also be in order on the track, and not occupy the same position: assert that new_node's position is strictly smaller than the positions of any other trains in the list. Also assert that no train on the track has the same id number as new_node (contains_train_id returns 0). 
4. `void print_trains(struct train *first)` -- this should print each train in the linked list using the method print_train (provided to you). It should start by printing "---------- The trains ---------- \n".
5. `int can_advance(struct train *current, int passengers_on_platform)` -- returns whether a train can safely advance. For a train to advance, the next train on the track must be more than one position unit ahead on the track, and there must be no passengers on the platform. Assert that the number of passengers on the platform is nonnegative, and that current != NULL.
6. `void advance_train(struct train *current, int passengers_on_platform)` -- increases a train's position if and only if the train can advance. 
7. `int num_trains(struct train *first)` -- returns the number of trains in the linked list. Return 0 if first is NULL.
8. `double avg_train_dist(struct train *first)` -- returns the average distance between trains. Returns 0 if first is NULL. Assumes a train is 1 km long.
9. `void remove_train_after(struct train *node)` -- removes the node directly after "node" -- this preserves the rest of the linked list and frees the memory of the removed node. Assert that node is not NULL.
10. `void clear_all_trains(struct train **first)` -- this removes all elements from the linked list that *first points to, freeing their memory. The actual node associated with first (**first) should be freed -- and the pointer to it (*first) set to NULL. Note that this takes in a pointer to a pointer!

The file **test_train.c** contains test cases for all of these functions.               
   
## Part Three: A Linked List of Stations

The file **station.h** contains a struct station, used to make double linked lists of stations. A train has a name, position on the track (a nonnegative integer), a pointer to a list of passengers, and pointers to the previous and next station.

The file **station.c** contains the implementation of the following functions:

1. `void insert_station_after(struct station *node, struct station *new_node)` -- inserts a new station new_node after node, linking node into the doubly-linked list.
2. `struct station* read_stations()` -- reads the file bloor_line.txt using fscanf and converts each line into a doubly-linked list of stations, with the positions given from the file.
3. `void add_passenger(struct station *curr_station)` -- adds a single passenger to the station curr_station.
4. `void add_n_passengers(struct station *curr_station, int n)` -- adds n many passengers to the station curr_station.
5. `int total_passengers(struct station *first)` -- counts the total number of passengers in the entire linked list(i.e in all stations).
6. `double average_wait_time(struct station *first)` -- returns the average wait time of all the passengers in all the stations. Note this is not the same as the average wait time at a given station, nor the average of those averages!   
7. `struct station* get_station_at_pos(int position, struct station *first)` -- returns the station located at position "position", NULL if a station is not found.
8. `void remove_all_stations(struct station **first)` -- removes and frees the memory of all the stations in the linked list beginning with first. *first should be NULL by the end. NOTE: in addition to freeing the memory of a station, you will also have to free the memory of its list of passengers (if it exists), and its name -- for every time your program calls malloc it needs to call free.

The file **test_station.c** contains test cases for all of these functions.                     
   
## Part Four: The Simulation

In **ttc.h**, you have a list of functions definitions, mostly developed by CSC 190 staff. I had to implement these two functions in **ttc.c**:

1. `void passengers_wait(struct station *kipling)` -- this increments each passenger's waiting time by one minute, at every station.
2. `void enter_passengers(struct station *kipling)` -- for each station, curr_station, this adds num_arriving_passengers many passengers to the station.

_In **sim.c** you will find the main function with some debug test cases._


***

### Valgrind

You could also verify all the memory that the code has allocated gets freed by the end. _Valgrind_ is a memory debugger, a tool for checking if your code contains any memory leaks (you could install Valgrind on your system if you don't have it).

For example, to test the passenger file, follow these steps on the command line: 

`make test_passenger`

`valgrind --tool=memcheck --leak-check=yes --show-reachable=yes --track-fds=yes ./test_passenger`

You'll hopefully get something that ends with:

`==2228== HEAP SUMMARY:`

`==2228== in use at exit: 0 bytes in 0 blocks`

`==2228== total heap usage: 9 allocs, 9 frees, 144 bytes allocated`

`==2228== `

`==2228== All heap blocks were freed -- no leaks are possible`

`==2228== `

`==2228== For counts of detected and suppressed errors, rerun with: -v`

`==2228== ERROR SUMMARY: 0 errors from 0 contexts (suppressed: 2 from 2)`

***
