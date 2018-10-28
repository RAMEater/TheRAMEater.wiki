# Not Enough Resources

This pack requires **at least 10 GB** to run. If you're having issues running the pack even with 10 GB, I suggest doing the following:

1) In the Twitch launcher, click your profile (top right)
2) Click Settings
3) On the left pane, click Minecraft
4) Scroll all the way down to advanced
5) Paste the following into the "Additional Java Arguments" field:

```-XX:+UnlockExperimentalVMOptions -XX:+UseG1GC -XX:G1NewSizePercent=20 -XX:G1ReservePercent=20 -XX:MaxGCPauseMillis=50 -XX:G1HeapRegionSize=16M```