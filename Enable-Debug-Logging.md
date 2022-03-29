The mod loader has a debug logging facility that is activated by the presence of an environment variable.

You need to add `DW2MC_DEBUG` as `1` to your user or system environment to make it start recording to the `debug.log`.

1) First, you search for "environment variables" in the Windows Start Menu.

![Use the Start Menu to search for Environment Variables](https://user-images.githubusercontent.com/33945568/160513149-03de3cb5-e4c3-47c5-b659-50c7c1bc0b7b.png)

2) You may arrive at the System Properties dialog, if not, you may skip this step.
You should click the "Environment Variables..." button on this dialog.

![System Properties dialog](https://user-images.githubusercontent.com/33945568/160513290-be8fc08f-412a-4c8b-a012-7aec8e70fa4f.png)

3) You will now see an Environment Variables dialog that looks similar to this one.
You should click either the "New..." button under the top section (for your user account's environment variables) or under the bottom section (for environment variables for all user accounts on the system).

![Environment Variables dialog](https://user-images.githubusercontent.com/33945568/160513365-042bf863-bcce-4f1f-a9c8-a817feb572c0.png)

4) You will now see a dialog similar to the following one.
Enter `DW2MC_DEBUG` as the variable name and `1` as the variable value.
![New Variable dialog](https://user-images.githubusercontent.com/33945568/160513559-90125aee-b7dc-4a76-8d79-8c3327e4ca39.png)

5) Press OK to save the environment variable.

6) Press OK to close the Environmental Variables dialog.

7) Press OK to close the System Properties dialog, if it is open.

8) Launch the Distant Worlds 2.
You will then see it begin to record a `debug.log` file in the game's directory.
This log file will *not* overwrite itself and will constantly grow.
You may need to delete it occasionally if it gets too large.

![debug.log file in the Distant Worlds 2 game directory](https://user-images.githubusercontent.com/33945568/160513798-54698e83-87c8-470c-8ad5-0ba672c38ff7.png)


