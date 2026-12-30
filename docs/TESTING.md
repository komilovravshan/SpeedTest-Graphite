# Version 2.6 verification

The tests cover individual components. They do not establish a guaranteed end-to-end display delay or a specific CPU budget.

| Check | Status |
| --- | --- |
| Linux x64 Go tests with race detection | 40 top-level tests passed |
| Synthetic load, idle transitions, time weighting and local HTTP transfer | Passed |
| Windows x64 cross-compilation and Go vet targeting Windows | Passed on Linux |
| PowerShell upload-rule lifecycle | Passed with mock policy commands |
| Dashboard, settings, speed digits and icon | Compared against the previous 2.6 render |
| Actual Windows desktop, adapter drivers, ETW, QoS, power, CPU and RAM | Pending a Windows run |

## Windows checklist before a stable release

1. Start without elevation. Verify one dashboard, one overlay and one tray icon. Try a second launch.
2. Test UZ, RU and EN on a 100% and a scaled display. Try all five positions. Confirm standard size is 210 × 30 physical pixels.
3. Transfer a file for 30 seconds. Compare rates with the same adapter and units. Check two number updates per second and the faster graph. Stop the transfer.
4. Unplug AC and reconnect. Test idle, sleep and resume. Check the numbers resume without a stale spike.
5. Test click-through on a real button, hover fade, dragging, full-screen hide and the tray menu after closing the window.
6. On a test machine, enable elevated tracking. Check traffic for a known app over Wi-Fi and Ethernet. Switch network, day and month.
7. If permitted, test an upload cap on a disposable test application. Remove the limit and confirm unrelated policies remain unchanged. Verify cleanup after Exit.
8. Run the optional online test once. Verify network failure is handled with the connection disabled.
9. Check startup and removal on a separate Windows profile. Disable startup before removing the app.
10. Record Windows build, power mode, adapter model and average CPU and working set after five minutes with the dashboard both open and closed. Exclude identifying details.
