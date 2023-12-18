## Azure AD B2C using OAuth2

- Original issue: https://github.com/wekan/wekan/issues/5242
- B2C feature added: https://github.com/wekan/wekan/commit/93be112a9454c894c1ce3146ed377e6a6aeca64a
- Similar like [ADFS](ADFS), but `email` is first of array `userinfo[emails]`

```
OAUTH2_ENABLED=true
OAUTH2_B2C_ENABLED=true
OAUTH2_USERNAME_MAP=sub
```
