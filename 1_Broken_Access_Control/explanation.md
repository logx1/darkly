
# Broken Access Control — IDOR

## Objective

The goal of this challenge is to access a profile that belongs to another user and find the flag in its private note. This is an example of **Broken Access Control**, specifically an **Insecure Direct Object Reference (IDOR)**.

## Steps

1. Open the forum and inspect the posts. The screenshots show the forum and a post authored by the staff user `wil`.
<img width="4851" height="2574" alt="screen_1_ form" src="https://github.com/user-attachments/assets/66ae3708-4ba7-4690-8da6-d4ac020344ea" />
2. Open the author's profile by selecting **View**. The profile page shows a user ID in the account information panel. In this lab, the ID is `k1asdfeditojrb4`.
<img width="4851" height="2574" alt="screen_2_click_on_profile" src="https://github.com/user-attachments/assets/1cd61227-95a9-40c8-9cb7-c3a39bffd022" />

3. view profile
<img width="4851" height="2574" alt="screen_3_flag" src="https://github.com/user-attachments/assets/da308331-892f-448e-8b51-b38447f991db" />

5. The profile is served at a URL that includes this identifier:

	```text
	http://localhost:4942/profile/k1asdfeditojrb4
	```

6. Request that profile directly, without signing in:

	```bash
	curl -s 'http://localhost:4942/profile/k1asdfeditojrb4'
	```

	The server returns the profile page, including the supposedly private note. The application uses the user ID from the URL to select the profile but does not verify that the requester is authorized to view it.
7. Extract the flag from the returned HTML:

	```bash
	curl -s 'http://localhost:4942/profile/k1asdfeditojrb4' | grep -o 'FLAG{[^}]*}'
	```

	The same command is saved in [exploit.sh](exploit.sh). Run it with `bash exploit.sh` while the lab service is running.

## Result

```text
FLAG{1d0r_ur_pr0f1l3_1s_m1n3}
```

## Why this works

The profile endpoint accepts a directly supplied object identifier and returns the corresponding user's data without an authorization check. Knowing or guessing another user's identifier is therefore enough to access their profile. In a secure implementation, the server must check permissions for every profile request and avoid exposing private fields to unauthorized users; hiding or changing the URL alone is not a fix.

## Screenshots

1. Forum page: [screen_1_ form.png](Resources/screen_1_%20form.png)
2. Staff post: [screen_2_click_on_profile.png](Resources/screen_2_click_on_profile.png)
3. Profile showing the private note and flag: [screen_3_flag.png](Resources/screen_3_flag.png)
