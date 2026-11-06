1.  Call to order (Chair-Bjorn)
1.  Notewell (Chair)
1.  Attendees
|-|-|
|Bjorn Hjelm (chair)|Yubico|
|Stas Mironov|Logius|
|Tom Clancy|MITRE|
|-|-|
1.  Adoption of Agenda (completed)
1.  Events. Bjorn and Tom discussed the upcoming OpenID Foundation workshop and conference, noting that the workshop is a hybrid event and the conference is in London. 
    1. OpenID Workshop 11/2/2026. Bjorn described the workshop opportunity to provide an update to the OpenID Foundation on the status and plans for the iGov WG. Tom volunteered to update the slides used for previous workshops and circulate those for comment among active WG participants. Bjorn said he would attend in person and offered to send the registration link to the listserv.
    1. Next WG meeting 11/10/2026
    1. [OpenID Conference (London)](https://openid.net/conference/) 2/2-4/2027 
1.  External Orgs and Liaisons. The group discussed the need to engage representatives from downstream iGov profile deployments, including Australia, Canada, and the U.S., to get feedback and avoid developing in a vacuum. Stas mentioned contact with a Dutch police organization architect who had feedback on the Dutch profile. Bjorn said he would get POCs from OIDF for international efforts that had not yet been looped in and contact them via email. 
1.  PRs (Tom)
    1. Markdown version of spec [https://github.com/openid/igov/pull/97](https://github.com/openid/igov/pull/97) Tom and Stas reviewed a pull request, discussing specific technical points such as DPoP validation, the use of the confirmation claim, and the requirement for the issuer in the response. They also discussed whether to make the protection of dynamic registration endpoints a "must" and reviewed references to the original OIDC specification and bearer token usage. 
1.  Issues (Tom)
    1. Update OpenID Connect profile [https://github.com/openid/igov/issues/98](https://github.com/openid/igov/issues/98) Participants agreed to review inventory of updates required, and getting other reps' pain points and requirements represented in Issue would help focus update on impactful changes.
    1. Stas raised a question about the deprecation of certain features, which Bjorn suggested should be tracked as an issue.
1.  Any Other Business (Chair)
    1. Stas noted that the Dutch group was interested in updating the OpenID Connect profile to align with the latest version. 
    1. Bjorn mentioned that all working groups are looking into PQC migration and that he would check other working groups' approaches.
1.  Adjourn (Bjorn)

Action Items
1. Bjorn: Find and send the Eventbrite invite for the OpenID Foundation workshop (November 3rd-5th) and the OpenID Foundation conference in London (first week of February) to the mailing list.
2. Tom: Perform a light update of the workshop presentation deck based on meeting minutes and send it to Bjorn.
3. Bjorn: Create a Google Drive folder for the workshop presentation deck so the team can comment or edit.
7. Tom: Continue working through Stas's PR comments offline, specifically reviewing the DPoP-related verification steps and the issuer requirement in the response.
8. Tom: Update the PR to change the "may" to "must" regarding protecting dynamic registration endpoints and remove the associated comment.
9. Tom: Resolve the reference issue regarding the original OIDC specification and the bearer token usage reference.
10. Stas: Add a comment to the existing issue about updating the OpenID Connect profile to capture input from the Dutch group.
11. Stas: Create a new issue regarding the deprecation of extended key usage for public certificates effective February 10th next year. [provided link](https://www.sectigo.com/resource-library/deprecation-of-client-authentication-eku-from-sectigo-ssl-tls-certificates)
12. Bjorn: Create a new issue for PQC migration and look at other working groups to see how they are capturing this requirement.