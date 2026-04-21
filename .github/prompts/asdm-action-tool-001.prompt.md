---
name: asdm-action-tool-001
description: Example action demonstrating how to create slash commands for AI coding tools
arguments:
  - name: param1
    description: Description of parameter 1
  - name: param2
    description: Description of parameter 2
---

# Action Tool 001

## Description
This is an example action that demonstrates how to create slash commands for AI coding tools.

## Usage
```
/action-tool-001 [options]
```

## Parameters
- `--param1`: Description of parameter 1
- `--param2`: Description of parameter 2

## Examples

### Basic usage
```
/action-tool-001 --param1 value1
```

### Advanced usage
```
/action-tool-001 --param1 value1 --param2 value2
```

## Related Specifications
See [specs4action001.md](../specs/specs4action001.md) for detailed specifications.

## Output
The action will produce output in the following format:
```
{
  "status": "success",
  "result": "...",
  "timestamp": "2024-01-01T00:00:00Z"
}
```
