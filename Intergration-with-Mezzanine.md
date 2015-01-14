## Mezzanine

Configure as usual, however insert `MezzanineBackend` in between `LDAPBackend` and `ModelBackend`.

Example:

```
AUTHENTICATION_BACKENDS = (
   'django_auth_ldap3.backends.LDAPBackend',
   'mezzanine.core.auth_backends.MezzanineBackend',
   'django.contrib.auth.backends.ModelBackend',
)
```

This ensures that Mezzanine's custom user profile models are loaded correctly.