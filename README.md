# Linux Process Management

## Project Overview

This project demonstrates how to manage processes in Linux using command-line tools. It covers starting background processes, listing running processes, terminating processes, monitoring system resources, and changing process priorities.

## Objectives

- Understand Linux process management.
- Start and manage background processes.
- Identify processes using Process IDs (PIDs).
- Terminate running processes.
- Monitor system resources using `top`.
- Understand process priority using `nice` and `renice`.
- Learn basic Linux process permissions.

## Environment

- **Operating System:** Ubuntu Server
- **User:** vagrant
- **Shell:** Bash
- **Tools:** `ps`, `grep`, `pgrep`, `kill`, `top`, `nice`, `renice`

## 1. Start a Background Process

Start a long-running process using the `sleep` command.

```bash
sleep 300 &
```

### Explanation

- `sleep 300`: Runs a process that waits for 300 seconds.
- `&`: Runs the process in the background.

The terminal displays the job number and process ID.

![Screenshot-1](Screenshot-1.png)

## 2. List Running Processes

Display all running processes:

```bash
ps aux
```

Find the sleep process:

```bash
ps aux | grep sleep
```

Alternatively:

```bash
pgrep sleep
```

### Explanation

- `ps`: Displays process information.
- `aux`: Displays processes across users and terminals.
- `grep`: Filters output based on a search pattern.
- `pgrep`: Finds process IDs by process name.

### Example Output

```text
vagrant  1615  0.0  0.0  6192  1020 pts/0  SN  08:32  0:00 sleep 300
```

The PID of the sleep process is `1615`.

## 3. Terminate a Process

Terminate the sleep process using its PID.

```bash
kill 1615
```

Verify that the process has stopped:

```bash
pgrep sleep
```

The command should return no output if the process has terminated and no other matching sleep processes are running.

To forcefully terminate a process if necessary:

```bash
kill -9 1615
```

**Note:** Use `kill -9` only when normal termination fails.

## 4. Monitor System Resources

Run:

```bash
top
```

The `top` command provides real-time information about running processes and system resources.

Useful keyboard shortcuts:

| Key | Function |
|---|---|
| P | Sort by CPU usage |
| M | Sort by memory usage |
| k | Kill a process |
| q | Exit top |

![Screenshot-2](Screenshot-2.png)

## 5. Change Process Priority Using nice

Start a background process with a nice value of 10.

```bash
nice -n 10 sleep 300 &
```

Find its PID:

```bash
pgrep sleep
```

### Explanation

The nice value determines the process's scheduling priority.

Nice values range from -20 to 19:

- `-20`: Highest scheduling priority.
- `0`: Default scheduling priority.
- `19`: Lowest scheduling priority.

## 6. Change Process Priority Using renice

Change the nice value of an existing process.

```bash
renice -n 5 -p 1615
```

Replace `1615` with the actual PID of your process.

### Permission Error Encountered

During this exercise, the following error occurred:

```text
renice: failed to set priority for 1615 (process ID): Permission denied
```

### Reason

The process was started with a nice value of 10.

Changing its nice value from 10 to 5 increases its scheduling priority. An ordinary Linux user generally cannot make this change without additional privileges.

### Solution 1: Use sudo

```bash
sudo renice -n 5 -p 1615
```

### Solution 2: Increase the nice value

An ordinary user can generally increase the nice value of their own process.

```bash
renice -n 15 -p 1615
```

### Verify the Process Priority

```bash
ps -o pid,ni,comm -p 1615
```

Expected output after successfully setting the nice value to 15:

```text
PID    NI   COMMAND
1615   15   sleep
```

![Screenshot-3](Screenshot-3.png)

**Important:** The nice value and scheduling priority are inversely related. A higher nice value means lower scheduling priority.

## 7. Troubleshooting

| Issue | Reason | Solution |
|---|---|---|
| Bad process ID | Typed `PID` instead of actual number | Use the real PID |
| Permission denied | Insufficient privileges | Use sudo when appropriate |
| Process not found | Process has already stopped | Check with `pgrep` |
| Nice value unchanged | Priority change was denied | Check permissions and current nice value |

## 8. Quick Command Reference

| Command | Description |
|---|---|
| `sleep 300 &` | Start a background process |
| `ps aux` | List processes |
| `pgrep sleep` | Find process PID |
| `kill PID` | Terminate a process |
| `kill -9 PID` | Forcefully terminate a process |
| `top` | Monitor system resources |
| `nice -n 10 sleep 300 &` | Start process with nice value 10 |
| `renice -n 5 -p PID` | Change process nice value to 5 |
| `ps -o pid,ni,comm -p PID` | Check process nice value |
| `jobs` | Display shell background jobs |

## 9. Conclusion

Through this project, I gained practical experience with Linux process management.

I learned how to:

- Start and manage background processes.
- List and identify running processes.
- Terminate processes using their PIDs.
- Monitor CPU and memory usage.
- Set process priorities using `nice`.
- Modify existing process priorities using `renice`.
- Understand Linux permissions and troubleshoot permission errors.

This project strengthened my understanding of Linux administration and command-line operations.
