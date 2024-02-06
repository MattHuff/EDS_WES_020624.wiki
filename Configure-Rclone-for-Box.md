[RClone](https://rclone.org/) is a program that allows you to connect to a cloud storage service. This system supports Google Drive, DropBox, and Box - including the MUSC Box system. However, the process isn't exactly clear, so I will provide documentation on how to connect your Box to Rclone.

## Install Rclone on Personal Computer

Before you can configure Box on the Cluster, you need to have access to an instance of Rclone with Internet access. The Palmetto cluster does not, so that means you will need to install Rclone on your personal computer.

If you have access to the `brew` command, you can easily install it:

```
brew install rclone
```

If this gives you an error message - likely because brew is not installed, then install it with the following commands:

```
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```

After installation, use the two commands it provides to make brew executable.

### Configure Box

Once Rclone is on your desktop, follow [their guidelines](https://rclone.org/box/) to install box:

```
rclone config
```

1. When asked which type of storage to configure, type "box".
2. When asked if Rclone should act on behalf of a user or a service account, type "user" or "1."
3. Do not select advanced configuration.
4. Finally, when it asks to automatically configure with a web browser, select "Y."

The last step will bring up a login page on your default browser. This is the generic Box login page, but I found that my MUSC credentials get me to MUSC's login page, followed by the two-factor authentication. After authenticating, you can give this instance of Rclone the ability to access your Box account.

## Install Rclone on Palmetto Cluster

As with most other packages on the cluster, I used Mamba/Conda to install Rclone:

```
mamba create -n rclone rclone
mamba activate rclone
```

### Configure Box

Run the same `rclone config` command in the cluster. Follow the same options - you may notice less options are listed than in the desktop configuration - until it asks to automatically configure with a web browser. This time, select "N" (we cannot perform an automatic configuration on the Cluster). It will provide you with a command to execute on a machine with an available web browser:

```
rclone authorize "box"
```

Run this command on your personal computer, which will take you through the same process as you did when you performed the automatic configuration. Once it is done, there will be a code in the command line. Copy it from the command line on your desktop to the command line on the cluster to give the cluster access to Box.