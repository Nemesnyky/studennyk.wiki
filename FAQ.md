Collective wisdom of "i spent an hour solving this issue, here's how it's done in 5 minutes".

# "The project needs to be deployed... enable Deploy in Configuration Manager"

You might encounter this prompt after doing seemingly nothing with the project:

![dep1700-prompt](https://github.com/Nemesnyky/studennyk/assets/65903794/f1e8eb4d-a665-48cd-a5c1-364c1bd6592f)

It's usually accompanied by this error:

![dep1700-message](https://github.com/Nemesnyky/studennyk/assets/65903794/ab6a5b3a-d0dd-41bf-9eb1-311fc37f9db8)

Fret not, little warrior, for you've done nothing wrong; you just need to switch the build target from `.net-7.0` to `.net-7.0-windows******`, like here:

![dep1700-fix](https://github.com/Nemesnyky/studennyk/assets/65903794/0647bd91-e9cd-42e4-8036-ec9d7760300b)

For no other reason than magic, this should solve the issue. From what I gather, the `*.build.appxrecipe` is only generated on widnows when using the windwows target mentioned above. Just `.net-7.0` does not suffice.

## Bragging

There is this long issue on the official maui repo: ["(App Name).build.appxrecipe does not exist."](https://github.com/dotnet/maui/issues/16975). It seems to be talking about the same issue, but none of the discussed there workarounds have worked for me. Still, if changing the target platform did not resolve the problem, you can try:

- clone the repo to a new location and try again
- add the `App` project to some new solution and try from there

Maybe there is another workaround in that issue that I missed.

# Program exited with code 2147942405

After updating to .Net 8 on Windows 10 you might end up running into this error:

![2147942405-message](https://github.com/Nemesnyky/studennyk/assets/65903794/55361d8b-c6bd-4738-a71a-364b72716445)

It seems to be related to this issue on Maui's GitHub: [MAUI App crashes...](https://github.com/dotnet/maui/issues/12080). One of the comments suggests this workaround:

![2147942405-workaround](https://github.com/Nemesnyky/studennyk/assets/65903794/afc4b0f2-f1f2-45b3-b37f-19a97a15806c)

You should try this, perhaps it works for you. It didn't work for me. Further research brought up this thread: [TypeInitializationException for WinRT.ActivationFactory (E_ACCESSDENIED)](https://github.com/microsoft/WindowsAppSDK/issues/3228). Unfortunately, it seems that this issue is not yet resolved, and is rooted in a Windows bug that is hard to track. Your best course of action is then to update Windows & VS to the newest version available.
