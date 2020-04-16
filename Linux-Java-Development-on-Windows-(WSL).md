**deploy/debug java code on a remote server using Intellij**: https://stackoverflow.com/questions/42380496/deploy-debug-java-code-on-a-remote-server-using-intellij/42392922#42392922

**Using IntelliJ with Windows Subsystem for Linux 2**: https://www.tomaszmik.us/2020/01/26/intellij-on-wsl/

**windows 10, intellij idea ultimate and wsl**: https://github.com/netdisco/netdisco/wiki/windows-10,-intellij-idea-ultimate-and-wsl

**How to make Intellij Idea Windows font to look like Mac OS X**: https://www.youtube.com/watch?v=X6txCbt2nFA

**YT Setup guide (non-IntelliJ):** https://www.youtube.com/watch?v=-atblwgc63E

**Wiki vs gh-pages**: https://stackoverflow.com/questions/31969868/how-to-store-github-wiki-as-part-of-source

**Check WSL version and install WSL2**    
`wsl -l -v` (in PowerShell). If it returns errors, then WSL1 is installed. Uninstall (???) and install WSL2
https://scotch.io/bar-talk/trying-the-new-wsl-2-its-fast-windows-subsystem-for-linux

**Convert existing WSL1 Ubuntu installed to WSL2**
`wsl --set-version <Linux Distro name> 2` (NOTE: You see installed distros via `wsl -l -v` in Windows cmd prompt)
NOTE: Inside WSL2 linux cmd prompt you can exec `explorer.exe .` and it will popup a Windows file explorer window.