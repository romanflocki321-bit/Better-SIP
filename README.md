# Superb Input Precision

## What does it do?

Superb Input Precision lets your inputs register at a higher precision than vanilla's discrete ticks, while staying as close to vanilla physics as possible. Vanilla normally processes queued inputs for the tick all at once. This mod tracks where in the tick they should be, so your clicks land when you actually want them to.

This build is Superb Input Precision v1.0.0-prerelease.5 by chizz (the unreleased code, commit 5ae08f8) with three small changes of mine. I haven't compiled or tested them.

My changes (src/inputs.cpp):

Ticks without a mid-tick click stay vanilla. The mod no longer recalculates them, which could cause tiny rounding differences, for example with force blocks.
The click correction survives a pause or focus loss. If you clicked right before pausing or tabbing out, the velocity correction is now still applied.
The corrected velocity is rounded like in vanilla. This removes tiny floating-point leftovers and should have almost no effect on gameplay.

I also added these changes to changelog.md.

Already in chizz's pre.5 (not my work):

Wave no longer uses tick splitting.
Wave collisions are predicted.
Movement is more accurate when you click or release during a head hit.
A small SIP watermark appears on the end screen.

Input latency is unchanged, and I can't promise that the wave lag is fixed.

## Credits

- Thanks to syzzi for the original CBF idea, this was obviously heavily inspired by it. [CBF GitHub](https://github.com/theyareonit/Click-Between-Frames)

- Thanks to alex/sinc0s for logo inspo and permission

## Bugs/Questions

I'm not an expert modder or coder, so don't be surprised if you find any bugs. Please leave a [bug report](https://github.com/ch-zzzy/Superb-Input-Precision/issues/new?template=bug-report.yml) if you have any issues.\
For questions, [ask here](https://github.com/ch-zzzy/Superb-Input-Precision/discussions/new?category=q-a) instead.
