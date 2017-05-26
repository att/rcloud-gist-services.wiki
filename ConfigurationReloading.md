# Configuration Reloading

The service supports reloading of the configuration file (application.yml)
without the need to restart the application. The application will only reapply
the configuration without the need to restart the application by use of the
`refresh` management endpoint (see [Management API documentation](./ManagementAPI.md)).
If the `refresh` endpoint or the all management endpoints are disabled then
the application must be restarted.

The management endpoint is protected by Basic Authentication, see the
[Configuration documentation](./Configuration) to how to configure the security
around the [Management endpoints](./ManagementAPI).

## Supported Refreshable Configuration Changes
The following are the sections that support applying the refreshed configuration
changes.

### gist keyservers
The `keyservers` section of the configuration can be updated with new keyservers.
There is a limitation that they cannot be removed from the configuration and
the change reflected but they can be disabled through the `active` property.

```yaml
gists:
  keyservers:
```
