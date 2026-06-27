# Maintenance Mode Bypass

This feature allows authorized users to log in and use the system while the site is in maintenance mode. 

By default, when maintenance mode is turned on, all requests to the site are blocked and a service unavailable (503) "Updating" page is shown. With this feature, administrators and key roles can bypass the block to perform validation, administrative tasks, or troubleshooting.

## Requirements

To use maintenance mode bypass, database reads must be allowed during maintenance. This is because the system needs to query the database to authenticate the user and check their roles.

Enable reads during maintenance in your `site_config.json`:
```json
{
  "allow_reads_during_maintenance": 1
}
```

## Configuration

The bypass behavior is configured via `site_config.json` using the following properties:

### 1. `maintenance_bypass_roles`
A list of role names that are allowed to bypass the maintenance block.
- **Type**: `list` of strings or a single `string`
- **Default**: `["System Manager"]`
- **Note**: The `Administrator` user is always allowed to bypass the block, regardless of this setting.

Example:
```json
{
  "maintenance_bypass_roles": ["System Manager", "Administrator Support"]
}
```

### 2. `maintenance_bypass_full_access`
Determines whether bypassed users (including `Administrator`) have full read-write access or if they operate in read-only mode.
- **Type**: `boolean` (`0` or `1`)
- **Default**: `0` (read-only mode)
- **Note**: If set to `0`, bypassed users can view the Desk and read data, but any database write operations (like creating/updating documents) will be blocked with an `InReadOnlyMode` error. Set to `1` to grant them full read-write access.

Example:
```json
{
  "maintenance_bypass_full_access": 1
}
```

## Example Usage

To put a site in maintenance mode while allowing the `System Manager` and `Administrator` to log in and perform read-write operations:

1. Configure `site_config.json`:
   ```json
   {
     "allow_reads_during_maintenance": 1,
     "maintenance_bypass_full_access": 1
   }
   ```
2. Turn on maintenance mode:
   ```bash
   bench --site yoursite.local set-maintenance-mode on
   ```
3. `Administrator` and users with the `System Manager` role can now log in and use the Desk normally. All other users will see the "Updating" maintenance screen.
