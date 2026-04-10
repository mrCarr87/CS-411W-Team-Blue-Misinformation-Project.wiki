**Authors:** Larry Teasley, 

The Misinformation Detector Chrome Extension lets you analyze any news article directly from your browser without leaving the page. It works with or without an account.

# Installation
1. Open Chrome and navigate to chrome://extensions
2. Enable Developer mode (toggle in the top-right corner)
3. Click Load unpacked and select the Extension/ folder from this repository
4. The MD icon will appear in your Chrome toolbar

# Using the Extension 
Click the MD toolbar icon to open the pop-up. The pop-up shows the title and domain of your current tab and checks whether it appears to be an article.

## Logged-in Use
Click Login in the pop-up header and sign in with your Misinformation Detector account credentials. Once authenticated:
* Your email address appears in the pop-up header confirming you are signed in
* Every analysis you run is automatically saved to your account history via /api/submit
* Saved analyses appear in your Dashboard on the web app, where you can add tags, compare articles, and view trends over time
* Your session token is stored locally in chrome.storage.local and persists across browser restarts until you log out or the token expires (1 hour)
To sign out, click Logout in the pop-up header.
