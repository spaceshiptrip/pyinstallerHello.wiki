Welcome to the pyinstallerHello wiki!


Steps to setup Python on your Windows system:

1. Install Python and make sure to include setting up the path
   https://www.python.org/downloads/windows/
1. Make sure to check the box to add to your path
1. Install Git - 64 bit version
   https://git-scm.com/download/win
1. There is a section for certificate - if using a system that has managed certs, choose that.
1. Open Terminal Powershell as admin
1. Add the permissions:
   ```
   Set-ExecutionPolicy RemoteSigned
   ```
1. Type `y` when asked to accept it
1. Open the powershell terminal as normal user and add:
   ```
   Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser
   ```
   - This will allow you to use venv  