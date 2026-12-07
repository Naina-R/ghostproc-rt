# GhostProc-RT Engineering & Interview Notes

## 1. Linux Syscalls & ELF Execution
- 

## 2. The `/proc` Filesystem
- 

## 3. Container Isolation Primitives
- **`capsh --print` -> `Current: =`**: An empty `=` means a standard user shell holds zero Linux capabilities (no granular root powers).
- **`/var/run/docker.sock`**: Owned by `root:docker` (`srw-rw----`). Access to this Unix socket lets a user control the Docker daemon and spawn privileged containers, making `docker` group membership a classic Linux privilege escalation path.

## 4. Detection Engineering & MITRE ATT&CK
- (Notes coming when we map behaviors to YAML rules!)

## 5. Clean Systems Engineering
- Keep Linux projects in native `ext4` (`~/projects/`), never `/mnt/c`, to preserve executable permissions and build speed.
- Never commit `.venv/` or compiled C binaries; track `requirements.txt` and C source code instead.