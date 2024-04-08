### Known issues

#### "Tower-Win64-Shipping.exe - Entry Point Not Found"
If Tower Unite attempts to load that's too large, it will crash with the shocking error message "Tower-Win64-Shipping.exe - Entry Point Not Found," followed by the description "The procedure entry point SymSetScopeFromInlineContext" could not be located in the dynamic link library C:\Windows\SYSTEM32\dbgeng.dll." This error may, for some reason, also open SteamVR. 

![dbgeng.dll error](https://i.imgur.com/cGH7I4K.png)

The technical reason for this error seems to be that Unreal Engine encounters an error code for which there is no registered error handler ([source forum post](https://forums.unrealengine.com/t/headaches-with-dbgeng-dll/929)). In this case, the error is likely that Tower Unite attempts to allocate more memory than can be virtually allocated by Windows.