---
marp: true
theme: default
class: default
size: 16:9
paginate: true
header: 國立陽明交通大學 電子與光子學士學位學程
headingDivider: 1
style: |
  section::after {
    content: attr(data-marpit-pagination) '/' attr(data-marpit-pagination-total);
  }
  
  .small-grid {
    display: grid;
    grid-template-columns: repeat(2, minmax(0, 1fr));
    gap: 1rem;
  }
  .small-grid img {
    width: 50%;
  }
  .middle-grid {
    display: grid;
    grid-template-columns: repeat(2, minmax(0, 1fr));
    gap: 1rem;
  }
  .middle-grid img {
    width: 75%;
  }
  .grid {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 10px;
  }
  .grid img {
    width: 100%;
  }
  .red-text {
    color: red;
  }
  
  .blue-text {
    color: blue;  
  }

  .small-text {
    font-size: 0.50rem;
  }
---

# Operating Systems (OS)
- The History of Operating Systems
- Operating System Architecture
- Coordinating the Machine’s Activities
- Handling Competition Among Processes
- Security
- Example: Windows, MacOS, UNIX, Linux, iOS, Android

# Functions of Operating Systems
- Control overall operation of computer
- Store and retrieve files
- Schedule programs for execution
- Coordinate the execution of programs

# Evolution of Shared Computing 
- Batch processing
- Interactive / real-time processing
- Time-sharing/ multitasking processing

# Batch Processing
- Data center computer operator
- First-in, first-out (FIFO)

![w:700](asset/image/ch04_batch_processing.png)

# Interactive Processing
- OS with remote terminals
- Users interact with the computer through terminals to provide input and receive output
- Response time is critical
![w:700](asset/image/ch04_interactive_processing.png)

# Time-Sharing / Multitasking Processing
- Multiple tasks share the CPU simultaneously
- OS dividing CPU time into intervals and switches between tasks rapidly
- Only one task is being performed at any given time

![w:450](asset/image/ch04_time_sharing_processing.png)

# Software Classification
- System Software
  - Operating systems
  - Utility programs
- Application Software
  - Productivity software
  - Social media software

![bg right:55% w:90%](asset/image/ch04_software_classification.png)

# Operating System Components
- Shell: communicates with users
  - Text based
  - Graphical user interface (GUI)
- Kernel: manages CPU, memory, and device
  - File manager (folder / path)
  - Device drivers (translator between OS and peripheral devices)
  - Memory manager (allocating / paging memory)
  - Scheduler and dispatcher (which is next to run / give CPU time)

  ![bg right:30% w:90%](asset/image/ch04_os_kernel_shell.png)

# Getting Computers Started (Bootstrapping)
- Bootstrapping: process of starting a computer and loading the OS into memory

![w:800](asset/image/ch04_booting_process.png)

# Processes
- Program: a static set of directions
- Process: the activity of executing a program 
- Process state: a snapshot of the activity
  - Value of program counter: current position in the program being executed
  - Values in general purpose registers
  - Values of Associated memory cells
- Process table: maintain all process information in main memory
  - Memory area assigned to the process
  - Priority
  - Ready (process is ready to run) / Waiting (process is waiting for an event)

 # Process Administration
- **Scheduler**: maintains the process table
  - Adds new processes.
  - Removes completed processes.
  - Decides whether a process is ready or waiting.
- **Dispatcher**: really execute the processes
  - Controls the allocation of time slices to the processes 
  - Process switch (context switch) by calling interrupt when the end of a time slice occurs.

# Time-Sharing between 2 Processes
- The CPU switches between processes to maximize utilization and minimize idle time.

![w:800](asset/image/ch04_time-sharing_between_two_process.png)

# Interrupts Handling
- Interrupt: a signal to the CPU indicating an event that needs immediate attention
- Steps
  - The CPU completes its current machine cycle
  - Save the current process’s state 
  - Execute interrupt handler, which is a part of the dispatcher
  - Selects the highest-priority READY process from the process table
  - Restarts the timer circuit and begins the next time slice

# Handling Competition among Processes
- If the competition is not handled properly, an race condition happens, which can lead to unpredictable or corrupted data

![w:800](asset/image/ch04_race_condition.png)

# Critical Section Problem
- Race condition is one of critical section problems.
- Solution of critical section problem is ensuring that only one process accesses shared resources at a time. 
- The code is generally partitioned into four sections
  - Entry section
  - Critical section / region
  - Exit section
  - Remainder section

# Test-and-Set Approach 
- The approach ensures that only one process at a time can execute in its critical section.
- Test-and-Set is an atomic instruction with hardware support (no interruption allowed).
- Semaphore is a control flag which  lock / unlock control to shared resources
- Critical region / section: A sequence of instructions that should be executed by only one process at a time
- Mutual exclusion: only one process at a time be allowed to execute a critical region

# Psudo Code of Test-and-Set approach
```python
# Test_and_Set() is a hardware-supported atomic instruction.
# Reading and updating the lock occur as one indivisible operation. (no interruption allowed)
def Test_and_Set():
    global lock
    old_value = lock
    lock = True
    return old_value

# Shared variable
lock = False  # Initially unlocked

# Entry section (busy waiting)
while Test_and_Set():
    pass

# Critical section

# Exit section (release the lock)
lock = False
   
# Remainder section
```

# Deadlock
- Processes block each other from continuing
- Conditions required for deadlock
  - Competition for non-shareable resources.
  - Resources are requested on a partial basis; that is, having received some resources, a process will request more later. (hold and wait)
  - Once a resource has been allocated; it cannot be forcibly retrieved.

# Deadlock Cases
- A deadlock resulting from competition for nonshareable railroad intersections
- Five philosophers sit around a table. Each needs both adjacent forks to eat, so they can eat only when both neighbors have put down both forks.

<div class="small-grid">
    <img src="asset/image/ch04_deadlock_dinning.png">
    <img src="asset/image/ch04_deadlock_railroad.png">
</div>

# Deadlock Detection and Avoidance
- Converting nonshareable resources (printer) into shareable ones (print queue)
- Requiring each process to request all its resources at one time
- Administrator uses his/her powers as “super-user” to forcibly retrieving some of the allocated resources

# Starvation and Aging
- Starvation: process cannot get the resources needed for a long time because the resources are being allocated to other processes.
- Aging: adding an aging factor to the priority of each request to prevent starvation.

# Security
- Problems
  - Insecure passwords
  - Unusual behavior
  - Sniffing software
  - Virus/worms/Trojan horses
- Counter measures
  - Auditing software (record and analyze activities)
  - Privilege levels & privileged instructions

# 2026年最常見密碼還是「123456」！

https://tech.udn.com/tech/story/123154/9895927?utm_source=udnpaper&utm_medium=email&utm_campaign=PIH0003

# Q1: An application needs to communicate with a newly installed printer. Which operating system component is primarily responsible for translating commands into operations understood by the printer?
- (A) Device driver
- (B) Memory manager
- (C) Scheduler
- (D) Shell

# Q2: A user launches the same application twice, creating two independent processes. Which statement is correct?
- (A) Both processes must have the same process state.
- (B) Both processes must have the same program counter value.
- (C) Each process must execute a different program.
- (D) Each process maintains its own execution state.

# Q3: When the current process's time slice expires, why must the operating system save its execution state before switching to another process?
- (A) To allow the process to resume execution later.
- (B) To restart the process from its first instruction.
- (C) To release all resources allocated to the process.
- (D) To increase the priority of the process.

# Q4: An operating system requires each process to request all the resources it needs at one time before execution. Which deadlock condition does this policy eliminate?
- (A) Competition for non-shareable resources
- (B) No preemption
- (C) Hold and wait
- (D) Exclusive access to resources

# Q5: A shared lock is initially False. Process A executes the atomic instruction TestAndSet(lock) before Process B executes it. What values are returned to A and B, respectively?
- (A) True, False
- (B) False, False
- (C) True, True
- (D) False, True
