## Persistence

- We could persist as a DLL but a lot of work is required to load it
- Compiling the payload to shellcode that can load itself would work better, however may be difficult

## Notes

- Named pipe handles are thread-safe, so read/writes are fine to do in separate threads

## TODO

*Plans page more up to date and organised until there is a roadmap*

- [x] Integrate with event viewer
- [x] LogRhythm MPE rules
- [x] Limit debug outputs to when debugging mode is active
- [x] Add a mode to the DLL to watch but not affect any functionality
- [x] Add a mode to the injector to drop privileges
- [x] Function logging regardless of argument type
- [ ] Process tree persistence (lowest priority)
- [ ] Control functions to change tracking dynamically (lowest priority)
- [x] Rewrite LunaJuice in C++ (will be neater and consistent) (lowest priority)