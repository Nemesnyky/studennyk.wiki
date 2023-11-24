After updating to .Net 8 on Windows 10 you might end up running into this error:

![2147942405-message](https://github.com/Nemesnyky/studennyk/assets/65903794/55361d8b-c6bd-4738-a71a-364b72716445)

It seems to be related to this issue on Maui's GitHub: [MAUI App crashes...](https://github.com/dotnet/maui/issues/12080). One of the comments suggests this workaround:

![2147942405-workaround](https://github.com/Nemesnyky/studennyk/assets/65903794/afc4b0f2-f1f2-45b3-b37f-19a97a15806c)


You should try this, perhaps it works for you. It didn't work for me. Further research brought up this thread: [TypeInitializationException for WinRT.ActivationFactory (E_ACCESSDENIED)](https://github.com/microsoft/WindowsAppSDK/issues/3228). Unfortunately, it seems that this issue is not yet resolved, and is rooted in a Windows bug that is hard to track. Your best course of action is then to update Windows & VS to the newest version available.