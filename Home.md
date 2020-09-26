Welcome to the `clapfn` wiki! Here be documentation. :pirate_flag:

## ArgumentParser

**Definition**
```nim
type
  ArgumentParser* = ref object of RootObj
    programName*: string
    fullName*: string
    description*: string
    version*: string
    requiredArgs: seq[RequiredArgument]
    storeArgs: Table[string, StoreArgument]
    switchArgs: Table[string, SwitchArgument]
```

Initialize an argument parser with this command.
```nim
var parser = ArgumentParser(programName: "mcp", fullName: "My Cool Program", description: "An example program.", verison: "0.0.0")
```