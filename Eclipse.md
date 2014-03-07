### Code Formatter

Install the C++ code formatter for Eclipse from [github.com/ethz-asl/programming_styleguide](https://github.com/ethz-asl/programming_styleguide).

### Eclipse on Ubuntu
Fix menu problem:
Add the following lines to ~/.bashrc:
`export UBUNTU_MENUPROXY=0`

### Enable Auto-Completion with C++11
Project Properties->C/C++ General->Preprocessor Include Paths, Macros->[Providers] tab->your Built-in Compiler Settings provider (toolchain dependent).
Click on "Workspace Settings" link which gets you to "Settings" property page, select [Discovery] tab and your provider again. There is "Command to get compiler specs", add "-std=c++11" in there.
