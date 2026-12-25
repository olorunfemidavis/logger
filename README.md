# Logger

A Windows app for watching logs live. It connects to a SignalR hub and lists each message as it arrives. I built it in 2020 to follow the logs of my own web apps.

## What it does

- Connects to the hub method you type in
- Searches the messages as you type
- Freezes scrolling, so you can read while new messages come in
- Clears the list

## Run it

1. Open `Logger.sln` in Visual Studio on Windows. You need .NET Framework 4.7.2.
2. In `MainWindow.xaml.cs`, change the `loghub` address to your own SignalR hub. The **Test** button calls a `ping` address in the same file.
3. Run the app, type the hub method name and click **Connect**.

## Status

No longer maintained.
