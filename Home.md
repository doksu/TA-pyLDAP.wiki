# TA-pyLDAP

Python LDAP Technology Add-On for Splunk

This app provides a generating command to directly query an LDAP directory from Splunk search without any dependencies or configuration. Simply install this app on your search head then use the ldapquery command like so: | ldapquery uri="ldap://ldap.example.com" basedn="dc=example,dc=com"

Please see below for more information regarding usage options and known issues.

N.B. This app uses the splunk-sdk-python-1.6.2 and python-ldap libraries.

---

### OVERVIEW

- Release notes
- Support and resources

### INSTALLATION AND CONFIGURATION

- Requirements
- Installation
- Configuration

### USAGE

---

### OVERVIEW

#### Release notes

##### About this release

Version 0.2.* of TA-pyLDAP is compatible with:

| Splunk Enterprise versions | 6.3+ |
| --- | --- |
| Platforms | Linux |
| Lookup file changes | None |

##### Fixed issues

- None

##### Known issues

- Unauthenticated binds to Active Directory currently fail (other LDAP implementations work well)
- STARTTLS support not yet implemented (use ldaps for the time being)
- This app is designed for use on Linux search heads and so is unlikely to work on Windows (which is also against best practices) or OS X (replacing _ldap.so and/or the whole python-ldap library provided in this app with that from OS X is likely to work)

#### Support and resources

Please post questions at <https://answers.splunk.com>, however this app is provided as is with no warranty, implied or otherwise; please see the LICENSE document for more information. Feedback about possible improvements and good news stories of how this app has helped your organisation are most welcome.

## INSTALLATION AND CONFIGURATION

### Requirements

#### Hardware requirements

- None

#### Software requirements

To function properly, TA-pyLDAP requires the following software:

- Splunk Enterprise 6.3+

### Installation

Simply install this app on your search head/s and restart Splunk.

### Configuration

No configuration is required. For your convenience, if you wish to use the same arguments in multiple ldapquery-based searches, we suggest using a macro.

## Usage

Here's a complex example utilising all the ldapquery command's optional arguments:

    | ldapquery uri="ldaps://ldap.example.com:636" verifycert=true scope=onelevel basedn="ou=users,dc=example,dc=com" binddn="dn=splunk,ou=serviceaccounts,dc=example,dc=com" bindpassword="password" ldapfilter="(objectClass=posixAccount)" attributelist="cn mail"

The reader may be wondering why this command has been implemented to use passwords in plain text. In organisations where unauthenticated binds are not permitted, service accounts are used and they always have far greater restrictions placed upon them than an ordinary user, especially the users who would typically have access to resources where the search string would be visible (such as the _audit index where searches are logged) and so it stands to reason that implementing arguably trivially-reversible encryption of credentials on the search head in this context is of no gain.