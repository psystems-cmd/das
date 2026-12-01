# User Story

As a user with a linked trading account, I want to pause new orders from the dashboard so I can check what has already been sent and decide when to resume.

## EARS requirements

1. When a user requests Pause or Resume, DAS shall accept the request only if the user has permission to control the linked account.
2. When the user selects Pause, DAS shall show **Paused** only after the worker has blocked new entries and saved the pause state. If DAS cannot verify the state, the dashboard shall show that the status is unavailable.
3. While paused, DAS shall block new entry submissions and continue to track orders already sent when the broker is reachable. Existing orders and their broker-side protection stay in place unless changed separately.
4. When the worker restarts, DAS shall keep new entries paused until an authorized user explicitly selects Resume.
5. If the status of an order already sent is unknown, DAS shall keep new entries paused until the broker confirms the order state.
6. When an authorized user requests Resume and the worker has verified the state of previously sent orders, DAS shall allow new proposals to be evaluated. Each proposal shall still pass the normal checks for approved rules, expiry, limits and required protection before submission.

## How

FastAPI checks permissions. PostgreSQL stores the pause state and the worker applies it before submission. A request already sent to the broker can still be accepted while the pause takes effect. The worker updates its status using the existing order reference.

With the simulated broker in `pytest`, check a proposal arriving after Pause, an order that fills during Pause, a restart, a broker timeout and an expired proposal after Resume. Also check that another account cannot change the pause state.

**For team review**

This draft assumes Pause applies to the selected account. Confirm whether a still-valid proposal from before the pause should be eligible after Resume.
