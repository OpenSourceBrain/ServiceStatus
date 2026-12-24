Security incident
#################
:date: 2026-12-20 17:30
:slug: 20261223-security-incident
:outagestart: 2026-12-20 16:44
:outagefinish: 2026-12-21 12:18

**Security incident, 20-21 December 2026: please change your OSB password**

On 20 and 21 December 2026, an unauthorised person gained access to the cloud systems that run Open Source Brain (OSB). We discovered this on 21 December and removed their access the same day.

The information accessed includes names, usernames, email addresses, profile details, lists of workspace files, and scrambled (hashed) passwords. We do not store actual passwords. So far, we have found no sign that user accounts or workspaces were changed.


**What you should do**

- If you log in with an OSB password, you will be prompted to change it when you next log in.
- If you have used the same password elsewhere, please change it there as well.
- Revoke and replace any passwords, API keys or tokens kept in your workspace files.

**Affected services**

- https://v2.opensourcebrain.org: website and logins are running, but you may need to log in again. Notebooks and workspace tasks are offline until they have been made safe.
- https://v1.opensourcebrain.org: running. If you had an account here before August 2022, please change that password too.

We are very sorry this happened. We will update this notice as our work continues.