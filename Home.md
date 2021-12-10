Welcome to the `clapfn` wiki! Here be documentation. :pirate_flag:

## ArgumentParser

**Definition**
```nim
type
  ArgumentParser* = ref object of RootObj
    programName*: string
    fullName*: string
    author*: string
    description*: string
    version*: string
    requiredArgs: seq[RequiredArgument]
    storeArgs: Table[string, StoreArgument]
    switchArgs: Table[string, SwitchArgument]
```

Initialize an argument parser with this command.
```nim
var parser = ArgumentParser(programName: "mcp", fullName: "My Cool Program",
                            description: "A test program.", version: "0.0.0",
                            author: "An Author <author@domain.com>")
```

## addRequiredArgument

**Definition:**
```nim
proc addRequiredArgument*(argparser: ArgumentParser, name: string,
    help: string) =
  let cla = RequiredArgument(name: name, help: help)
  argparser.requiredArgs.add(cla)
```

Add a required argument to `ArgumentParser`'s `requiredArgs` sequence.
```nim
parser.addRequiredArgument("in_file", "Input file.")
```

## addStoreArgument

**Definition:**
```nim
proc addStoreArgument*(argparser: ArgumentParser, shortName: string,
    longName: string, usageInput: string, default: string, help: string) =
  let cla = StoreArgument(shortName: shortName, longName: longName,
      usageInput: usageInput, value: default, help: help)
  argparser.storeArgs[removeDashes(shortName)] = cla
  argparser.storeArgs[removeDashes(longName)] = cla
```

Add an optional "storage" argument to `ArgumentParser`'s `storeArgs` table.
```nim
parser.addStoreArgument("-o", "--out", "output", "out.file",
                        "Specify the output file.")
```

## addSwitchArgument

**Definition:**
```nim
proc addSwitchArgument*(argparser: ArgumentParser, shortName: string,
    longName: string, default: bool, help: string) =
  let cla = SwitchArgument(shortName: shortName, longName: longName,
      value: default, help: help)
  argparser.switchArgs[removeDashes(shortName)] = cla
  argparser.switchArgs[removeDashes(longName)] = cla
```

Add an optional "switch" argument to `ArgumentParser`'s `switchArgs` table.
```nim
parser.addSwitchArgument("-d", "--debug", false, "Enable debug printing.")
```

## parse
**Definition:**
```nim
proc parse*(argparser: ArgumentParser): Table[string, string] =
```

Parse the arguments and return a `Table[string, string]` containing all the arguments and flags.
```nim
let args = parser.parse()

echo args["out"]
echo args["debug"]
```
`parse()` returns `string` values for *every* parameter, so you will have to manually convert values to `int`s and `bool`s as needed.
```nim
import strutils  # for parseBool()

let isDebug = parseBool(args["debug"])
```