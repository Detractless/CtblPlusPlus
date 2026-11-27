# CTBL++ (archived)

## Archived: no longer maintained

CTBL++ was an experimental Cold Turkey Blocker add-on I started in June 2026 while learning to code. It ran as a guest inside another app: a patched Cold Turkey UI plus background services. That meant less control, more edge cases, and a dependence on Cold Turkey not changing.

I'm now mainly on macOS, I don't have a Windows machine for this, and I'm not going to buy one just to keep it alive. My time is going to [Leko](https://github.com/Detractless/leko-enforcer): macOS-first, voice-first, with much less UI and less tinkering.

The code and published builds stay public for anyone who still needs them. Nothing here is supported.

## What it did

It added a queued delay lock to Cold Turkey Blocker: a change you queue runs after a delay you chose in advance, so there is no unlocked moment for an impulse to act on. A background engine and two watchdogs made the enforcement layer hard to kill.

It required the paid version of Cold Turkey Blocker on Windows. It is not a crack or bypass, and it is not affiliated with or endorsed by the Cold Turkey developer.

## Known problems

Issues #10 (lock, sleep, and hibernate) and #11 (uninstall and account recovery) were reported but never confirmed fixed. An experimental recovery build, v0.0.0.4-test, contains attempted fixes, but it was never tested on Windows and its source changes are not in this repository. Treat both problems as unresolved. Do not install this on a machine you cannot restore.

## Source access

The public tree omits the private enforcement files: watchdogs, vault sealing, and HMAC signing. I am not publishing them as a zip. Access is handled by the existing 7-day request bot in [issue #9](https://github.com/Detractless/CtblPlusPlus/issues/9). Comment `[YourUsername]::Request Full Access` to start the countdown, or `[YourUsername]::Forget Full Access` to cancel or revoke. The bot checks that the commenter matches the username and adds you as a push collaborator to the private repo after the wait.

## If you still use it

- The last builds, including the recovery test builds, are on [Releases](https://github.com/Detractless/CtblPlusPlus/releases).
- Building from source needs Windows, Cold Turkey Pro at its default install path, the .NET 10 SDK, Node.js, and an Administrator terminal. Run `ctbl.bat`, then `Deploy.ps1`.
- `Deploy.ps1` keeps a timestamped backup of the original web folder so you can roll the patch back.

## License

MIT. Free to use, modify, and distribute with attribution.
