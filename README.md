# Superb Input Precision

## What does it do?

Superb Input Precision lets your inputs register at a higher precision than vanilla's discrete ticks, while staying as close to vanilla physics as possible. Vanilla normally processes queued inputs for the tick all at once. This mod tracks where in the tick they should be, so your clicks land when you actually want them to.

Unofficial version of Superb Input Precision, based on chizz's pre.5 with the newer code from the author's GitHub.

My changes:

Stable Timing (on by default, can be turned off in the mod settings): ticks have equal length, so that frame time variation doesn't shift clicks. A click made after the frame's last tick waits for the next one.
A tick without a click partway through stays vanilla.
The click's velocity correction is no longer lost after pausing or tabbing out.
The corrected velocity is rounded like in vanilla.

This build is Superb Input Precision v1.0.0-prerelease.5 by chizz (the unreleased code, commit 5ae08f8) with three small changes of mine. I haven't compiled or tested them.

# Superb Input Precision (unofficial modified version)

**Original mod by chizz:** https://github.com/ch-zzzy/Superb-Input-Precision
Copyright (c) 2026 chizz, MIT License.

This is an unofficial modified version. It is not made, endorsed or supported by chizz.
Please do not report bugs from this version to the original author.
Report them here: https://github.com/romanflocki321-bit/Better-SIP/issues

## Credits

- chizz: the original Superb Input Precision
- syzzi: the original Click Between Frames idea
- alex/sinc0s: logo inspiration and permission to the original author
- Includes code from Click Between Frames, Copyright (c) 2025 theyareonit, MIT License (see THIRD_PARTY_NOTICES.md)
