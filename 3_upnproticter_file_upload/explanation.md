# Unrestricted Avatar Upload

## Summary

This local Darkly challenge demonstrates **unrestricted file upload**. The avatar upload endpoint accepts a file that is not an image, showing insufficient validation of uploaded content. The application confirms the issue and exposes the challenge flag after the upload.

## Walkthrough

1. Sign in to the lab account. The screenshot records the login step; credentials are intentionally not repeated here.
   ![Signing in to the lab account](Resources/1%20user%20some%20old%20methode%20to%20get%20password%20and%20i%20login%20as%20student.png)

2. Open **Profile settings** and locate the Avatar upload form.
   ![Profile settings and avatar upload form](Resources/2%20after%20i%20login%20i%20go%20to%20edit%20profile.png)

3. Submit the supplied `lo.py` test file in place of an image. The application accepts it and shows the success message and flag in the settings page URL.
   ![Unrestricted upload accepted and flag displayed](Resources/3%20after%20i%20uplod%20script%20in%20place%20of%20profile%20photo.png)

The local helper script is [exploit.sh](exploit.sh); the harmless test file is [Resources/lo.py](Resources/lo.py). Run them only against the authorized local training instance.

## Vulnerability and impact

The endpoint trusts a user-provided upload without robustly checking that its content is a permitted image. Depending on how uploaded files are stored and served, this can enable storage of unexpected content, content-type confusion, or—if executable files are served or interpreted—more serious compromise.

## Recommended fixes

- Allow only required image formats and verify the actual file content by decoding it; do not rely only on the filename or client-supplied MIME type.
- Re-encode accepted images and discard the original bytes and metadata where feasible.
- Enforce size limits and generate server-side filenames.
- Store uploads outside executable/public application paths, and serve them with a safe content type and `Content-Disposition` policy.
- Apply authorization and CSRF protections to upload actions.
