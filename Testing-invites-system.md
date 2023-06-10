# Steps for testing Invites system

1. Open in browser A `https://app.staging.fairdrive.fairdatasociety.org/`.
2. Login with Metamask.
* 1. Try logging in when you have a network in your Metamask other than Sepolia.
* 2. Try logging in when you have Sepolia network in your Metamask.
3. Create pods and upload some files.
4. Logout.
5. Login again using different Metamask networks. All files should be available on different networks.
6. Reset cookies and local storage for the site.
7. Login again. And check that files are available.
8. Navigate to the "Invite" section on the left side of the menu.
<img width="871" alt="Screenshot 2023-06-10 at 11 45 40" src="https://github.com/fairDataSociety/fairdrive-theapp/assets/1595061/4c88f1b4-0c1a-4ced-832e-f21c89d129a8">

====
9. Open URL `https://bbapi.fairdatasociety.org/v1/invite/inviter/YOUR_ETH_ADDRESS`