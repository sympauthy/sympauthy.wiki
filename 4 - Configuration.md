# Configuration
SympAuthy is fully configurable through its configuration file or environment variables. 

This design allows you to deploy a fully configured SympAuthy instance on any kind of infrastructure and have it ready to use as soon as it starts up.

## How to configure

SympAuthy relies on the configuration mechanism of [Micronaut](https://docs.micronaut.io/latest/guide/#config).

Configuration 

## Configuration keys

You have additional [configuration keys](https://docs.micronaut.io/latest/guide/configurationreference.html) to configure the underlying Micronaut server.

### ```advanced```

This section holds configuration that will change the general behavior of the server.

| Key | Type | Description | Required<br>Default |
| - | -| - | - |
| ```user-merging-strategy``` | string | - ```by-mail```: a person connecting using multiple provider (email+password, any third-party provider) will be merged as long as they have used the same email.<br> - ```none```: a person connecting using multiple provider will have a end-user by provider. | YES<br>```by-mail``` |
| ```keys-generation-strategy``` | string | | YES<br>```autoincrement``` |
| ```jwt``` |  | | YES |

#### ```advanced.jwt```

| Key | Type | Description | Required<br>Default |
| - | -| - | - |
| ```public-alg``` | string | | YES<br>```rs256``` |
| ```private-alg``` | string | | YES<br>```rs256``` |

#### ```advanced.hash```

| Key | Type | Description | Required<br>Default |
| - | -| - | - |
| | | | |

### ```auth```

| Key | Type | Description | Required<br>Default |
| - | -| - | - |
| ```issuer``` | string | [Issuer](https://datatracker.ietf.org/doc/html/rfc7519#section-4.1.1) of each JWT tokens issued by this app. | YES<br>```<urls.root>``` |
| ```audience``` | string | [Audience](https://datatracker.ietf.org/doc/html/rfc7519#section-4.1.3) of the JWT tokens issued for end-user authentication (ex. OAuth2 access and refresh tokens). | NO |
| ```token``` | object | Configuration related to authentication tokens issued by this app. See [auth.token](#auth.token) for more details. | NO |

#### ```auth.token```

| Key | Type | Description | Required<br>Default |
| - | -| - | - |
| ```access-expiration``` | duration | Amount of time the end-user can be considered authenticated after the access token has been issued. | YES<br>```1h``` |
| ```refresh-enabled``` | boolean | If set to ```true```, this app will issue refresh tokens that can be used to obtain a new access token without the end-user having to go through the authentication flow. | YES<br>```true``` |
| ```refresh-expiration``` | duration | Amount of time the refresh token can be used to obtain an access token after it has been issued. The refresh token will never expire if this key is not present. | NO |

### ```claims.<id>```

This section holds the configuration of claim that can be collected by this authorization server. 

There is two group of claims that can be collected by this authorization server:
- [Standard claims](#standard-claims).
- 

#### Standard claims

| Key | Type | Description | Required<br>Default |
| - | -| - | - |
| ```<id>``` | string | One of the [OpenID defined claims](https://openid.net/specs/openid-connect-core-1_0.html#StandardClaims). |  **YES** |
| ```enabled``` | boolean | Enable the collection of this claim for end-users. If disabled, the claim will never be stored by this authorization server even if it is made available by a client or a provider. In case this config is changed, it is up to the operator of the authorization server to clear the claim that have been already collected. | **NO**<br>,,```false``` |

#### Custom claims



### ```clients.<id>```

This sections holds the configuration of all clients that will be authorized to authenticate theirs users with this authorization server.

| Key | Type | Description | Required<br>Default |
| - | -| - | - |
| ```<id>``` | string | Uniq identifier of the client. | **YES** |
| ```secret``` | string | A secret shared between the client and the authorization server. | **YES** |
| ```allowed-redirect-uris``` | array of URL | A list of URLs where the client is allowed to ask the redirection of the end-user at the end of the OAuth2 authorize grant flow. See [this section](#clients.<id>.allowed-redirect-uris) for more details. | NO |


#### ```clients.<id>.allowed-redirect-uris```

If the list is empty, the client will be authorized to use any redirect uri. It is **RECOMMENDED** to configure a list for production environment to avoid known attacks.

### ```providers.<id>```

This section holds the configuration of all the [third-party provider](#) the end-user can use to authenticate and create its account.

| Key | Type | Description | Required<br>Default |
| - | -| - | - |
| 
| ```name``` | string | Name of the provider that will be displayed to the end-user in the interfaces. **ex.** Google | YES | **YES** |
| ```ui``` | object | | NO |
| ```user-info``` | object |  Endpoint called to obtain end-user info from the provider. See [user info keys](#user-info-keys) for more details. | - OAuth2: ***YES***<br>- OpenID connect: NO |
| ```oauth2``` | object | Info to initiate an OAuth2 authorization code grant flow with the provider. See [OAuth2 keys](#oauth2-keys) for more details. | NO |

#### ```providers.<id>.user-info```

| Key | Type | Description | Required<br>Default |
| - | -| - | - |
| ```url``` | url | Endpoint URL to get end-user information from the provider. **ex.**  | **YES** |
| ```paths``` | object | Object containing [JSONPath](https://goessner.net/articles/JsonPath/) to use to extract the end-user info from the response of the user info endpoint. The **key** is one of the [path key](#user-info-path-keys). The **value** is the [JSONPath](https://goessner.net/articles/JsonPath/). | **YES** |

##### User info path keys

#### ```providers.<id>.oauth2```

| Key | Type | Description | Required<br>Default |
| - | -| - | - |
| client-id | string | An identifier provided by the provider to identify authentication initiated by this authorization server. | **YES** |
| client-secret | string | A secret provided by the provider. It must only be shared between the provider and this authorization server. | **YES** |
| scopes | string | Scope requested to the provider to access the info of the user. | **YES** |
| authorization-url | The OAuth2 authorize url where to redirect the end-user to initiate an authentication with this provider. | **YES** |
| token-url | url | The OAuth2 token endpoint this authorization server should contact to obtain an access tokens |
| token-auth-method | string | How this authorization server should pass the client id and the client secret to the token endpoint. | **YES** |

### ```urls```

| Key | Type | Description | Required<br>Default |
| - | -| - | - |
| ```root``` | absolute url | The url at which the end-user can access the root of the application.  | **YES** |
| ```flow``` | object | The urls where the end-user will be redirected during authentication. See [urls.flow](#urls.flow) | YES<br>Internal flow |

#### ```urls.flow```

This configuration holds the URL where the end-user will be redirected during its authentication. Sympathy already includes a complete [authentication flow](https://github.com/sympauthy/sympauthy-flow). 

The authorization flow may be completely [customized]() and served by a completely different server than the authorization server. All the domains listed in this configuration will automatically be added to the CORS for the flow API.

| Key | Type | Description | Required<br>Default |
| - | -| - | - |
| ```sign-in``` | url | The URL where the end-user will be enabled to sign-in using any supported methods (password or third party providers) | YES<br>/sign-in |
| ```error``` | url | The URL where the end-user will be redirected if an error occurs during the authentication. | YES<br>/error |




<!--stackedit_data:
eyJoaXN0b3J5IjpbMTg5MjA2NTA2MiwtOTA3NzU5NzQwLC0xMj
MwMDQ0NjcwLC01NDE1NjY1MzgsMTk0MjUxMTUzOCw2MjQ3Mjc4
OTksMjAxNzgyODEyNyw4NTc0Nzc5NjUsLTEyOTA5ODYxMzAsNz
EwNTM2ODg4LC0xODE3OTYzOTI3LDEzNjYwMDU4ODUsLTE4Nzk5
MzYyMTddfQ==
-->