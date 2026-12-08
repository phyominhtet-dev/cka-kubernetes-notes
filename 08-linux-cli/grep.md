# grep — Linux Text Search

`grep` searches files or command output for a word/pattern and prints matching lines. It is similar to Ctrl+F, but works in the terminal.

## Syntax

```bash
grep [OPTIONS] "PATTERN" filename
```

Example:

```bash
grep "error" app.log
```

## Common options

| Option | Purpose |
|---|---|
| `-i` | Ignore uppercase/lowercase |
| `-w` | Match a whole word |
| `-n` | Show line numbers |
| `-v` | Show lines that do not match |
| `-c` | Count matching lines |
| `-r` | Search files recursively in a directory |
| `-l` | Print filenames containing a match |
| `-o` | Print only the matched text |
| `-E` | Use extended regular expressions |
| `-F` | Search a fixed literal string |
| `-A N` | Show N lines after a match |
| `-B N` | Show N lines before a match |
| `-C N` | Show N lines before and after a match |

**Note:** `-c` counts matching lines, not every occurrence of the pattern on those lines.

## Practical examples

```bash
# Case-insensitive search
grep -i error app.log

# Show matching line numbers
grep -n ERROR app.log

# Exclude matching lines
grep -v ERROR app.log

# Count matching lines
grep -c ERROR app.log

# Match either ERROR or WARNING
grep -E "ERROR|WARNING" app.log

# Show nearby context
grep -A 2 ERROR app.log
grep -B 2 ERROR app.log
grep -C 2 ERROR app.log

# Search all files under a directory
grep -r "timeout" ./logs
```

## Pipe (`|`) with command output

The pipe sends the output of one command to the next command.

```bash
# Find a Pod name across all Namespaces
kubectl get pods -A | grep redis

# Find the blue Pod and read its Namespace from the first output column
kubectl get pods -A | grep blue

# Find lines containing error (case-insensitive)
kubectl get pods -A | grep -i error

# Find the API server process
ps -aux | grep kube-apiserver

# Search kubelet logs
journalctl -u kubelet | grep -i error
```

Flow:

1. `kubectl get pods -A` lists Pods from all Namespaces.
2. `|` passes the output to grep.
3. `grep redis` prints lines containing `redis`.

## Kubernetes troubleshooting caution

`grep` filters text; it does not understand Kubernetes resource status. Searching for the word `error` can miss Pods whose STATUS is `ImagePullBackOff` or `CrashLoopBackOff`.

Use Kubernetes inspection commands as well:

```bash
kubectl get pods -A
kubectl describe pod <pod-name> -n <namespace>
kubectl logs <pod-name> -n <namespace>
```

## Quick memory

- `-i`: ignore case
- `-n`: line number
- `-v`: invert match
- `-c`: count matching lines
- `-E`: extended regular expressions
- `-A / -B / -C`: show context around matches
