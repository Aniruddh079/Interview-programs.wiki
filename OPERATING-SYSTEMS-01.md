# INTRODUCTION
## Operating system
Interface b/w user and hardware

## Operating system functions
* Convenience
* Throughput
* resource management
* Process management (CPU scheduling alg)
* Storage management (hard disk) (through file system)
* Memory management (RAM)

## Types of Operating system
### 1. Batch Operating System
This type of operating system does not interact with the computer directly. There is an operator which takes similar jobs having the same requirement and groups them into batches. It is the responsibility of the operator to sort jobs with similar needs.

### 2. Multiprogramming OS
They can be simply illustrated as more than one program is present in the main memory and any one of them can be kept in execution.

### 3. Multiprocessing OS
Here, more than one CPU is used for the execution of resources. It betters the throughput of the System.

### 4. Multitasking OS
It has facility of a Round-Robin Scheduling Algorithm. It can run multiple programs simultaneously.

### 5. Real time OS
Real-time systems are used when there are time requirements that are very strict like missile systems, air traffic control systems, robots, etc. 

**Hard RTOS:** time constraints are very strict and even the shortest possible delay is not acceptable.

**Soft RTOS:** time-constraint is less strict.

### 6. Distributed OS
These are referred to as **loosely coupled systems** or distributed systems. These systems’ processors differ in size and function. The major benefit of working with these types of the operating system is that it is always possible that one user can access the files or software which are not actually present on his system but some other system connected within this network i.e., remote access is enabled within the devices connected in that network.

### 7. Network OS
**Tightly coupled systems**. These systems run on a server and provide the capability to manage data, users, groups, security, applications, and other networking functions. These types of operating systems allow shared access to files, printers, security, applications, and other networking functions over a small private network.

# PROCESS STATES
## Long-Term Scheduler or Job Scheduler
It selects processes from the pool (or the secondary memory) and then maintains them in the primary memory’s ready queue.
## Short-Term Scheduler or CPU Scheduler
 It chooses one job from the ready queue and then sends it to the CPU for processing.
![image](https://github.com/Aniruddh079/Interview-programs/assets/83583501/92c4e985-4d53-48c5-96a4-5607b370c5bc)
## Medium-Term Scheduler
It stops the process from executing in order to make space for other processes. Swapped out processes are examples of this, and the operation is known as swapping. The Medium-Term scheduler here is in charge of stopping and starting processes.
![image](https://github.com/Aniruddh079/Interview-programs/assets/83583501/3d47c1b5-249e-4354-970c-8360d46bad18)
<html>
<body>
<!--StartFragment-->

Parameters | Long-Term | Short-Term | Medium-Term
-- | -- | -- | --
Type of Scheduler | It is a type of job scheduler. | It is a type of CPU scheduler. | It is a type of process swapping scheduler.
Speed | Its speed is comparatively less than that of the Short-Term scheduler. | It is the fastest among the other two. | Its speed is in between both Long and Short-Term schedulers.
Purpose | A Long-Term Scheduler helps in controlling the overall degree of multiprogramming. | The Short-Term Scheduler provides much less control over the degree of multiprogramming. | Medium-Term reduces the overall degree of multiprogramming.
Minimal time-sharing system | Almost absent | Minimal | Present
Function | Selects processes from the pool and then loads them into the memory for execution. | Selects all those processes that are ready to be executed. | Can re-introduce the given process into memory. The execution can then be continued.

<!--EndFragment-->
</body>
</html>

# Important Linux commands
![image](https://github.com/Aniruddh079/Interview-programs/assets/83583501/ca074b9b-b131-40d5-b0c7-7127de4b4372)
![image](https://github.com/Aniruddh079/Interview-programs/assets/83583501/adf53e61-93ba-4f90-8542-f3d8284b65a2)

# SYSTEM CALLS
A system call is a method for a computer program to request a service from the kernel of the [operating system](https://www.javatpoint.com/os-tutorial) on which it is running.
<html>
<body>
<!--StartFragment-->

Process | Windows | Unix
-- | -- | --
Process Control | CreateProcess()ExitProcess()WaitForSingleObject() | Fork()Exit()Wait()
File Manipulation | CreateFile()ReadFile()WriteFile()CloseHandle() | Open()Read()Write()Close()
Device Management | SetConsoleMode()ReadConsole()WriteConsole() | Ioctl()Read()Write()
Information Maintenance | GetCurrentProcessID()SetTimer()Sleep() | Getpid()Alarm()Sleep()
Communication | CreatePipe()CreateFileMapping()MapViewOfFile() | Pipe()Shmget()Mmap()
Protection | SetFileSecurity()InitializeSecurityDescriptor()SetSecurityDescriptorgroup() | Chmod()Umask()Chown()

<!--EndFragment-->
</body>
</html>

<html>
<body>
<!--StartFragment-->

Parameters | fork() | exec()
-- | -- | --
Basics | It is an operation used in the UNIX OS that lets a process create its copies that do not replace the original process. | It is also an operation used in the UNIX OS, but it creates child processes that replace the parent process or the previous process.
Types of Processes | Both parent and child processes exist in the system after making this function call. | After calling the exec(), only the child process exists. No parent process is present since the child process replaces it.
Result and Similarity | The child process created via the fork() system call is always similar to its parent process. They both coexist. | The child process created via the exec() system call replaces its parent process.
Address Space | Since the parent and child process coexist after the fork() system call, they reside in different address spaces. | Since the child process replaces the parent process, it also replaces its address space. Thus, they both have the same address space in the system.

<!--EndFragment-->
</body>
</html>