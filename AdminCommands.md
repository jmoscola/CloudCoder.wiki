Some tasks, such as creating courses, have not yet been incorporated
into the CloudCoder webapp.  These "administrative commands" require
you to log into the webapp server and run the command from the
command line.

## Logging in

Use ssh to log into the webapp server.  Either log into the **cloud** account
directly, or log into an account that can execute the `sudo` command.
For example, if you installed the webapp on an EC2 server, you might
use a command like

```bash
ssh -i keyfile ubuntu@hostname
```

where `keyfile` is the file containing your key pair, and `hostname` is the
hostname of the server.

Once logged in:
if you didn't log into the **cloud** account directly, switch to the
**cloud** account:

```bash
sudo su cloud
```

Once you are running as the **cloud** user, change directory to
the directory containing the web application jar file.  For example, if you
used the [[Bootstrap]] script, use the command:

```bash
cd /home/cloud/webapp
```

## Running the command

Now you can use the webapp jar file to run the administrative command:

```bash
java -jar cloudcoderApp-vX.Y.Z.jar commandname
```

(`X.Y.Z` refers to the CloudCoder version number.  You can use the
`ls` command to see which version jar file you have.)

You will replace `commandname` with the name of the command you
want to run.