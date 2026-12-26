# Weak Password-Reset Token

## Summary

This Darkly challenge demonstrates an insecure password-reset flow. The reset token was predictable from account information instead of being a cryptographically random, single-use secret delivered through a verified channel. As a result, the reset process could be abused to take over the target account.

## Evidence and walkthrough

1. A forum post hints that the password-reset feature is vulnerable.
   ![Forum hint about the password-reset flow](Resources/1%20find%20post%20tips%20sad%20the%20forget%20password%20is%20wike.png)

2. The target's public profile reveals the account email used for the reset challenge.
   ![Target profile and email](Resources/2%20check%20his%20profile%20and%20get%20his%20mail.png)

3. The reset page accepts the target email address.
   ![Password-reset request](Resources/3%20put%20email%20for%20do%20forgit%20password.png)

4. The resulting reset URL exposes the weakness: its token is derived predictably from the email address rather than being an unpredictable secret.
   ![Predictable reset token shown in URL](Resources/4%20the%20website%20use%20email%20in%20md5%20and%20he%20not%20send%20mail%20hi%20put%20the%20url%20and%20tokin%20diractly.png)

5. The site confirms that the password was updated.
   ![Password update confirmation](Resources/5%20the%20password%20updated.png)

6. After signing in, the account settings page displays the challenge flag.
   ![Account settings and challenge flag](Resources/6%20after%20i%20log%20in%20i%20go%20to%20setting.png)

## Impact

Anyone who can identify an account could potentially generate or reproduce its reset token and change that account's password. This can lead to account takeover and exposure of account data.

## Recommended fixes

- Generate reset tokens using a cryptographically secure random-number generator; never derive them from an email, username, or other predictable data.
- Send reset links only to the account's verified email address.
- Make tokens short-lived, single-use, and securely invalidated after use or after another reset is requested.
- Avoid exposing reset tokens in logs, analytics, referrer headers, or other URLs beyond the reset flow.
- Rate-limit reset requests and monitor for unusual activity.
