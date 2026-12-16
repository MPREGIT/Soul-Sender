Soul Sender — Adaptive Safety & Account Capacity Management


Overview


Soul Sender is equipped with an Adaptive Safety System designed to intelligently manage account capacity, control sending rates, reduce flooding risks, and prevent disruptions during campaign execution.


The system continuously monitors sending activity through intelligent account selection, restriction management, and error handling mechanisms. It dynamically manages sending capacity based on the operational status and availability of each account.


Core Features


Intelligent Account Management




LRU Rotation: Accounts are selected based on their last sending activity. The account with the oldest last-send timestamp receives priority.


Independent Cooldown: Each account has an independent cooldown period, with a default interval of 60 seconds and up to 15 seconds of Jitter.


Warm-up System: Gradually increases daily account capacity according to how long an account has been registered in the system, using progressive limits of 10, 20, 40, and 80 messages.


Account Capacity Management: Manages sending capacity across individual accounts and the entire system through hourly and daily limits.




Sending Limits & Rate Control


The system uses the following default limits:




Maximum of 5 messages per hour per account.


Maximum of 80 messages per day per account, subject to Warm-up restrictions.


Maximum of 500 messages per day across the entire system.




All these limits can be adjusted through the administrative panel.


Intelligent Telegram Error Management




FloodWait Management: When a FloodWait response is received, the affected account is fully parked for the duration specified by Telegram. The waiting period is not restricted to a two-hour maximum, ensuring that longer restrictions are respected.


PeerFlood Protection: When PeerFlood is detected, the affected account is parked for 24 hours. If the condition occurs again within a seven-day period, the account is automatically disabled pending administrator review.


Circuit Breaker: Automatically pauses campaign execution when at least half of the enabled accounts become unavailable.


Progressive Error Cooldown: Gradually increases cooldown periods in response to consecutive errors. The account's error state is reset following administrator review.


Idempotent ACK: Reprocessing the same ACK does not duplicate statistics or consume hourly, daily, or global sending capacity more than once.




Safety & Account Capacity Dashboard


A dedicated Safety & Account Capacity section is available in the administrative panel, providing visibility into:




Daily usage for each account.


Last sending activity.


Next account availability time.


Error history and current error status.


PeerFlood status.


Current capacity limits and Cap status.




Administrators can also directly modify Cooldown, Jitter, and hourly, daily, and global sending limits through the bot interface.


Deployment & Validation


The Adaptive Safety System has been deployed within the project environment. Operational checks and final test suites have been successfully completed.


The implementation has undergone validation to verify account status handling, worker execution, and system behavior.


Summary


Soul Sender's Adaptive Safety System combines LRU Rotation, Independent Cooldown, Warm-up, FloodWait Management, PeerFlood Protection, and Circuit Breaker mechanisms into a unified framework for account capacity management and sending activity control.


The primary objective is to reduce flooding risks, account restrictions, and account freezing while improving the stability and reliability of campaign execution.


Important Notice: These mechanisms are designed to reduce the likelihood of account restrictions and operational disruptions. However, they cannot guarantee complete immunity from account bans, freezes, or other Telegram restrictions. Obtaining recipient consent, respecting platform policies, and complying with Telegram's official limitations remain essential.

