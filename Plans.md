- Stabilise hooking
  - Potentially move to library such as PolyHook
- Improve performance
  - Do log processing in separate thread so main code not interrupted
- Log suppression
  - Equal events should not log twice, but should have quantity specifier
  - Log every second, and process / check for duplicates that can be grouped
- Rewrite loader in C++
  - At the moment it mostly uses C++ calls
- RPC
  - RPC control over implants for dynamic loading / updates / command & control
  - Should not be necessary to run, just an enhancement
- Support for modules
  - Load individual functions dynamically and connect to hooks
  - Allows the ability to create quick actions
- Support for rules
  - Quickly act on threats with configurable rules
  - Loaded functions can be executed to mitigate threats
  - Rules can define logging behaviour

## Flows

### Hook

1. Hook called
2. Rules evaluated to determine behaviour
3. (?) Create logging thread with input data (communicate with throughout)
4. (?) Call additional pre-call hooks
5. (?) Call wrapper hooks (original function in middle)
6. (?) Call post-call hooks
7. (?) Pass return data and any changes to logging thread
7. Exit hook

## To Consider
- Do we record what gets changed by pre/post-call hooks too?