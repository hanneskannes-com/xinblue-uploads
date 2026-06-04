# xinblue-uploads

Temporary public-URL host for Instagram Reels upload pipeline.

Each upload creates a GitHub Release, the IG Graph API pulls the video from the release asset URL, then we delete the release.

Auto-managed by `tools/upload/instagram.py` — do not commit manually.
