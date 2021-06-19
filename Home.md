Welcome to the Virsh-Gui wiki!


## Where are the settings stored?
Currently settings are stored in the following directory:

`~/Library/Application Support/Virt_Server/settings.json`

In this file you can set the port to listen on.

## How to setup Virt Server in Virt Commander:

First you need to start a new Virt Server. This can be done by running the following command after downloading the .jar file:
`java -jar virt_server.jar`

Or opening the .App file if your on MacOS.

After that open Virt Commander (this only works if your version is 0.5 or higher) and open the Application Settings.
Enter the Remote Address (which is the IP of the machine that hosts Virt Server) and the port. Like so:
`http://192.168.2.X:8001`

If you immediately want to connect you deselect the `Use local`-option and click `Apply Settings`. When this is done the connection is made, if everything is setup right the machines on the server-host should be visible.
