# SympAuthy

**SympAuthy** is an open source server that can be easily deployed in your infrastructure to provide:
- authentication of end-users and applications.
- authorization of end-users and applications.
- end-user account management.

Its main design concepts are:
- **single audience**: SympAuthy is designed to be used by a single application or a group of applications sharing the same end-users.
- **on premise**: SympAuthy is designed to be deployed alongside your applications and used only by your applications.
- **OAuth2 & OpenID compliant**: you can interface your app to your SympAuhty instance using any compliant OAuth2 or OpenID client library. **Ex.** Spring security OAuth2.
- **easy to configure**: all the configuration can be done through configuration files or environment variable 
- **easy to deploy**: we want you to be able to deploy your own instances of SympAuthy in your infrastructure in a matter of minutes.

## Terminology

- **authorization server**: The server issuing access tokens to the client after successfully authenticating the resource owner and obtaining authorization.
- **claim**: A piece of information collected on the end-user. They can be collected by this authorization server, transmitted by a client or obtained from a third-party provider.
- **client**: A software requiring authentication to protect its resources.
- **end-user**: A person trying to access protected resources of the client and requiring an authorization.
- **provider**: A trusted third-party service able to authenticate the user.

## Typography

- ```<param>```: Refers to the value of a configuration parameter. You can find more details about it in the [configuration](/) section of this documentation.

## Table of Contents

<!--stackedit_data:
eyJoaXN0b3J5IjpbMTkwNzUxMTY5NSwzNjY3MjM3NTMsMTU3NT
kxNzM3MSwtMjczODg5MzM4LDEwMTI3MzkwNzgsLTI0NzI3MTA5
NSwtMTYyMTIwOTI4NSwtMTcwMjc1MDMwMiwtMjcxODI3NzU4LD
I1NDI1MzM2MiwxOTc5Nzc4NjI4LC01ODc4ODQ2OTZdfQ==
-->