# Execa Grep

Can't use grep at the moment due to OSX not using GNU grep.

```typescript
execa("grep", ["-roPh", "-e", "process\\.env\\.\\K[0-9a-zA-Z_]*", ...files])
  .then((result) => {
    const { stdout } = result;

    return Array.from(new Set<string>(stdout.split("\n"))).filter(
      (variable) => variable.trim().length > 0,
    );
  })
  .catch((error) => {
    // EXIT STATUS Normally the exit status is 0 if a line is selected,
    // 1 if no lines were selected, and 2 if an error occurred.
    if (error.exitCode === 1) {
      const { stdout } = error;

      return Array.from(new Set<string>(stdout.split("\n"))).filter(
        (variable) => variable.trim().length > 0,
      );
    }

    throw error;
  })
```