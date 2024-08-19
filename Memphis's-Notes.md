# Memphis's Notes

## Persistence

- We could persist as a DLL but a lot of work is required to load it
- Compiling the payload to shellcode that can load itself would work better

## TODO

- [x] Integrate with event viewer
- [x] LogRhythm MPE rules
- [x] Limit debug outputs to when debugging mode is active
- [ ] Add a mode to the DLL to watch but not affect any functionality
- [ ] Add a mode to the injector to not drop privileges
- [ ] Function logging regardless of argument type
- [ ] Process tree persistence (lowest priority)
- [ ] Control functions to change tracking dynamically (lowest priority)
- [ ] Rewrite LunaJuice in C++ (will be neater and consistent) (lowest priority)