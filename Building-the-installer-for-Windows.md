Since the Caltech circulation desk staff are all running Windows-based computers, _Lost It!_ currently only has configurations for creating installers for Windows.  Here is the procedure to follow:

1. Run `make ABOUT.html` **on a macOS or Linux system**. This converts the `README.md` file into a self-contained `ABOUT.html` file with inlined graphics. It requires both [pandoc](https://pandoc.org) and [inliner](https://github.com/remy/inliner), hence the need to run the command on a Mac or Linux system.  (In other words, this is not a mistake: you need to run this step on a non-Windows computer before proceeding with the rest of the steps.)
2. Next, [build the Windows application](https://github.com/caltechlibrary/lostit/wiki/How-to-build-the-self-contained-Lostit!-application) normally.
3. Start up [Inno Setup](http://jrsoftware.org/isinfo.php).
4. Open `dist\installers\windows\lostit_innosetup_script.iss` in Inno Setup.
5. Run the command `Build` ➜ `Compile` in Inno Setup.

The result of these steps should be an installer program left in the `dist` subdirectory.