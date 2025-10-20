markdown
# Online Food Delivery Queue System  
> *Where code meets cuisine — a smart, modular delivery management system built in C.*

## Overview  
This project simulates a **complete food delivery management system** using fundamental **data structures in C** — arrays, queues, linked lists, hash tables, and graphs — all working in harmony to mimic real-world operations of an online delivery platform.

The program allows managing orders, tracking customers, maintaining delivery history, calculating shortest delivery routes, and preventing duplicate IDs using hashing.

## Core Features  

| Module | Description | Data Structure Used |
|:--|:--|:--|
| **Orders** | Add and view active orders with priority levels. | Array |
| **Delivery History** | Maintain a circular queue of delivered orders. | Circular Queue |
| **Customer Profiles** | Manage unique customer records (no duplicate IDs or names). | Singly Linked List |
| **Route Planner** | Compute shortest delivery paths between zones. | Graph + Dijkstra’s Algorithm |
| **Order Storage** | Store and search order IDs efficiently. | Hash Table |

## Modular Architecture

```

food_delivery/
│
├── main.c            # Central control & menu
├── common.h          # Global structs, macros, constants
├── orders.h          # Order insertion & viewing
├── history.h         # Delivered order management
├── customers.h       # Customer record system
├── routes.h          # Dijkstra’s shortest path for routes
├── storage.h         # Hash-based order ID registry
├── Makefile          # (Optional) For automated building on Linux/Mac
└── build_run.bat     # (Windows) Compile & run easily

````


## 💻 Installation & Setup

### 🪟 For Windows Users
1. Ensure **GCC** is installed (from MinGW or Code::Blocks).
2. Clone or download the folder.
3. Run the project using:
   ``` bash
   build_run.bat

This compiles and automatically runs your program.

### For Linux/Mac Users

1. Open terminal inside the project folder.
2. Run:

   ```bash
   make
   ./food_delivery_system
   ```


## Menu Options

| No. | Feature               | Function                 |
| :-- | :-------------------- | :----------------------- |
| 1   | Add Order             | `insertOrder()`          |
| 2   | View Orders           | `displayOrders()`        |
| 3   | Add Delivered Order   | `addHistory()`           |
| 4   | View Delivery History | `displayHistory()`       |
| 5   | Add Customer          | `addCustomer()`          |
| 6   | View Customers        | `displayCustomers()`     |
| 7   | Show Shortest Routes  | `dijkstra()`             |
| 8   | Insert Order ID       | `insertOrderID()`        |
| 9   | Search Order ID       | `searchOrderID()`        |
| 0   | Exit                  | Close program gracefully |


## Zones Map (for Route Planner)

| Zone | Label |
| :--- | :---- |
| A    | 0     |
| B    | 1     |
| C    | 2     |
| D    | 3     |
| E    | 4     |

Uses **Dijkstra’s Algorithm** to compute minimum distance from any starting zone.


## Example Run

```
===============================================
      ONLINE FOOD DELIVERY QUEUE SYSTEM
===============================================
1. Add Order
2. View Orders
3. Add Delivered Order
4. View Delivery History
5. Add Customer Profile
6. View Customer Profiles
7. Show Shortest Delivery Paths
8. Insert Order ID
9. Search Order by ID
0. Exit
==============================================
Enter your choice: 1
Enter Order ID and Priority (1-High, 2-Med, 3-Low): 101 1
Order 101 added with priority 1
```


## Algorithms & Data Structure Highlights

* **Priority-based Array** → order queue simulation
* **Circular Queue** → fixed-size delivery history
* **Linked List** → dynamic customer management
* **Linear Probing Hashing** → order ID search efficiency
* **Dijkstra’s Algorithm** → shortest path delivery optimization

## Tools Used

* **Language:** C
* **Compiler:** GCC / MinGW
* **IDE:** Visual Studio Code
* **OS Compatibility:** Windows / Linux / macOS

## Future Enhancements

* Integrate file-based storage for persistent data.
* Add order sorting based on priority automatically.
* Simulate real-time delivery updates with timestamps.
* Expand graph dynamically for more zones.

## Credits

**Created by:** *Bhavya*

> “Feed the system with logic, and it delivers efficiency.” 

## License

This project is open for learning and experimentation.
Use it to understand **data structures in real-world systems** — not for commercial deployment.

Towards smarter, greener, and faster cities.
