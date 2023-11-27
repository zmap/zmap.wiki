Q: **Can multiple ZMap scans be run in parallel?**

A: While ZMap does use a unique value per-host to determine what traffic is in response to a scan it initialized (and not background traffic/noise), it's not advised to run multiple scans on the same machine due to resource contention concerns.

Q: **Will ZMap TCP SYN scans interfere with the OS's TCP stack?**

A: ZMap's TCP SYN packets shouldn't interfere with the OS stack. We have our own internal network stack, but if there's a normal TCP connection, it'll just look like a spurious packet and both sides will ignore the other.