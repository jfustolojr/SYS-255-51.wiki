## How to Secure SSH
### 1. Enter root in device making the change.
### 2. Ensure you have another user you can SSH with
### 3. Use nano or vi to edit /etc/ssh/sshd_config
### 4. Change one line only:
Line before change: "#PermitRootLogin yes"

Line after change: "PermitRootLogin no" (Notice the '#' is gone)
### 5. Test