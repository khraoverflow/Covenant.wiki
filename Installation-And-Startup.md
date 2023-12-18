Installation
Be sure to clone Covenant recursively to initialize the git submodules: ``git clone --recurse-submodules https://github.com/khraoverflow/Covenant``

## Option 1 - Dotnet Core

The easiest way to use Covenant is by installing dotnet core. You can download dotnet core for your platform from [here](https://dotnet.microsoft.com/download/dotnet-core/8.0).

Be sure to install the dotnet core version 8.0 SDK!

Once you have installed dotnet core, we can build and run Covenant using the dotnet CLI:

```
git clone --recurse-submodules https://github.com/khraoverflow/Covenant
cd Covenant/Covenant
dotnet run
```
Then navigate to https://127.0.0.1:7443

## Option 2 - Docker
Covenant can also be run with Docker. There are a couple of gotchas with Docker, so we only recommend using docker if you are familiar with docker or are willing to learn the subtle gotchas.

```
git clone --recurse-submodules https://github.com/khraoverflow/Covenant
#docker install:
cd Covenant
docker build -t covenant .
cd Covenant/Data
docker run -it -p 7443:7443 -p 80:80 -p 443:443 --name covenant -v $PWD:/app/Data covenant
```
The ``-it`` parameter is a Docker parameter that indicates that we should begin Covenant in an interactive tty, and can be excluded if you would not like to attach to the tty.

The ``-p`` parameters expose ports to the Covenant Docker container. You must expose port 7443 and any other ports you would like to start listeners on.

The ``-v`` parameter creates a shared Data directory between the host and the container. Be sure to specify an absolute path to your data directory, a relative path will not work.

Once Covenant has been started, you can disconnect from the interactive interface at any time by pressing ``Ctrl+p`` and ``Ctrl+q`` consecutively.

To stop the container, you can run:
```
docker stop covenant
```
And to restart Covenant interactively (with all data saved), you can run:
```
docker start covenant -ai
```
Alternatively, to remove all Covenant data and restart fresh, you can remove and run again (again, be sure to replace the "</absolute/path/to/Covenant/Covenant/Data>" with your own absolute path!):
```
docker rm covenant
docker run -it -p 7443:7443 -p 80:80 -p 443:443 --name covenant -v </absolute/path/to/Covenant/Covenant/Data>:/app/Data covenant --username AdminUser --computername 0.0.0.0
```
## Registration
After starting Covenant, you must register an initial user through the web interface. Navigating to the web interface will allow you to register the initial user.


Once the initial user has been registered, open registration will be closed, and new users will have to be created by an Administrative user.