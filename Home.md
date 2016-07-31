
[Source](http://www.ryadel.com/en/microsoft-net-core-1-0-0-vs2015-tooling-preview-update-2-fails-install-error-0x81f4000-fix/) 
To get past the issue open a command prompt, navigate through the folder where you downloaded the Microsoft .NET Core 1.0.0 VS2015 Tooling Preview Update 2 executable file and type the following:

dotnetcore.1.0.0-vs2015tools.preview2 SKIP_VSU_CHECK=1
