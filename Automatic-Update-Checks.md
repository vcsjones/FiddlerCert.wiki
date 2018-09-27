Automatic Update Checks
==============

Fiddler Cert Inspector can periodically check for updates to alert you of a new version. When you first use Fiddler Cert Inspector, you are presented with the option of enabling update alerts.

Release notes and downloads are always available on GitHub for preview prior to installation.

**Q:** How often does Fiddler Cert Inspector check for updates?
<br>
**A:** Updates are checked at startup and then once a day if the update server returns a valid response. If an error occurred while checking for updates, it will try every 5 minutes until a valid response comes back, then switch back to once a day.

**Q:** What URL is checked for updates?
<br>
**A:** Fiddler Cert Inspector uses the GitHub releases API to check for a later version. The exact URL is `https://api.github.com/repos/vcsjones/FiddlerCert/releases/latest`.

**Q:** What information is included in the update check?
<br>
**A:** A user agent value of `vcsjones/FiddlerCert` is included as required by GitHub. No telemetry of Fiddler Cert Inspector itself is included, nor is any user information. Other information that you may consider sensitive such as your IP address will be indirectly included and seen by GitHub.

**Q:** What information is stored by GitHub?
<br>
**A:** Please refer to [GitHub](https://help.github.com/articles/github-terms-of-service/) for more information on their privacy and information storage.

**Q:** How do I change the check for update setting?
<br>
**A:** Click the "Certificates" Inspector in Fiddler, then the gear icon in the upper-right corner on the tab. You do not need to restart Fiddler for the changes to take effect. If you are enabling check for updates, it will immediately result in an update check being performed when the setting is enabled.